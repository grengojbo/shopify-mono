# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A **Cloudflare Worker** that lets the Shopify store **Bbox** (non-Plus, Shopify Payments unavailable in Ukraine) accept online payments via **monobank acquiring (plata by mono)**, with automatic fiscalization through **Вчасно.Каса** and reminders for unpaid orders. Full requirements live in [PRD.md](PRD.md) — read it before making architectural decisions; this file is a working-agreement summary, not a replacement.

The shared core is built: `src/routes/` has `/create-invoice`, `/mono-webhook`, `/capture`; `src/cron.ts` handles the schedule; `src/lib/` holds the mono client, ECDSA verifier, money helpers, and Shopify Admin client; `migrations/0001_init.sql` defines the D1 schema. The Path A UI Extension lives in `app/extensions/mono-pay-button/`. Two Shopify apps are managed as code: `app/shopify.app.toml` (bbox-mono-pay, the extension app; CI deploys it on every push to `app/**`, so a key missing from the file disappears from the Dashboard) and `admin-app/shopify.app.toml` (Bbox-Worker-Integration, the Admin API app; deployed by hand). Never edit either app in the Dev Dashboard — change the file and deploy. Path B (`/payment-session`, Payments Apps API) is still pending Payments Partner approval — see PRD.md §16 for the remaining order of work.

## Language

`CLAUDE.md` and `PRD.md` are the only English-first documents. Everything else produced in this repo — chat responses, commit messages, PR titles/bodies, code comments — must be in **Ukrainian**.

## Core Principles

- **Simplicity first** — make each change as small as possible; touch only what is necessary.
- **No laziness** — find root causes, not temporary patches. Hold to senior-developer standards.
- **Minimal impact** — keep diffs focused and avoid introducing regressions.
- **Free tier only** — no Cloudflare Queues, no paid add-ons. Retries go through Cron + D1, not a queue.

## Tech stack

- **Runtime:** Cloudflare Workers (`nodejs_compat`), **Hono** framework.
- **State:** Cloudflare **D1** (SQLite) — not KV; hold-flow invoice lookups must stay strongly consistent over multi-day windows.
- **Schedule:** Cloudflare **Cron Triggers** for reminders and unpaid-order cleanup.
- **Crypto:** Web Crypto API (`crypto.subtle`) only — no Node crypto deps. ECDSA (P-256/SHA-256) webhook validation.
- **Secrets:** `wrangler secret put` — never in code or `wrangler.toml`.
- **Fiscalization:** mono-native integration with Вчасно.Каса — zero fiscalization code in the Worker unless PRD.md §8's open question resolves to "authorization issues the receipt," in which case a direct Вчасно API fallback is needed for `hold` capture.

## Architecture

**Two Shopify-layer paths, one shared core** (PRD.md §2). The core — Worker routes, mono client, D1 schema, fiscalization, cron — never changes between paths; only how payment confirmation reaches Shopify differs.

| | Path A (launch first) | Path B (after Payments Partner approval) |
|---|---|---|
| Customer flow | Thank You page → manual "Сплатити" button → redirect to mono | Picks mono in checkout → Shopify auto-redirects |
| Confirms payment via | Admin API (`orderMarkAsPaid` / transaction) | Payments Apps API (resolve/reject payment session) |
| Ghost unpaid orders | Yes — needs cleanup | No |

Do not attempt to auto-redirect from the Thank You page on Path A — Checkout UI Extensions cannot do this; a visible button the customer clicks is the ceiling.

**Routes** (PRD.md §4): `/create-invoice` (A), `/payment-session` (B), `/mono-webhook` (A+B), `/capture` (A+B), `/cron`, `/health`.

**debit vs hold** (PRD.md §7): line items tagged `made-to-order` force `hold` (capture on readiness); everything else is `debit` (charged immediately). Never issue a fiscal receipt on hold *authorization* — only on capture/debit-success.

**ECDSA webhook validation is the highest-risk implementation detail** (PRD.md §6): mono signs with DER-encoded ECDSA, but `crypto.subtle.verify` expects raw r‖s (IEEE P1363). A DER→P1363 converter is mandatory before verification, and it must run against the **raw request body bytes**, not re-serialized JSON. Write a unit test against a real sample webhook before wiring this into the route.

**D1 schema** — see PRD.md §9 for the reference `invoices` / `webhook_log` tables. `webhook_log` exists specifically for idempotency (mono may deliver the same status more than once) and audit.

## Security

This is a **financial integration** — it moves real money and issues real fiscal receipts. Treat every change touching money, signatures, or secrets as security-sensitive, not routine.

### Mandatory test coverage (write these before/alongside the code — follow TDD for anything touching money or signatures)

- **ECDSA webhook signature** — valid signature accepted; tampered body rejected; tampered/wrong signature rejected; DER→P1363 conversion tested against a real mono sample payload (not a synthetic one); missing/malformed `X-Sign` header rejected with 400 and no side effects.
- **Idempotency** — replaying the same `invoice_id + status` webhook twice must not double-mark an order Paid, double-fire a reminder, or double-write `webhook_log`.
- **Amount integrity** — invoice amount is always derived server-side from the live Shopify order via Admin API; add a test/assertion path that fails closed if a route ever accepts a client-supplied amount.
- **Race conditions** — webhook arriving before the invoice row is persisted; capture called on an already-expired or already-captured hold; concurrent webhook deliveries for the same invoice.
- **Fail-closed behavior** — any crypto verification error, D1 write failure, or Admin API error must abort the mutation (never mark Paid/Authorized) rather than continue optimistically.
- **Secrets hygiene** — no test should assert against or log a real token; use fixtures/mocks for `MONO_TOKEN` / `SHOPIFY_ADMIN_TOKEN` in CI.

### GitHub Actions

Four workflows live in `.github/workflows/`. `ci.yml` and `security.yml` gate every merge to `main`; `deploy-worker.yml` and `deploy-app.yml` ship the Worker and the Shopify app after merge:

- **`ci.yml`** — install → typecheck → lint → unit tests with coverage → a dedicated coverage-threshold check on security-critical modules (mono client, ECDSA verifier, webhook handler) → `wrangler deploy --dry-run` to catch config drift. It drives the `typecheck`, `lint`, `test:coverage`, and `test:coverage:critical` scripts in `package.json`, and uses the `CLOUDFLARE_API_TOKEN` repo secret for the dry-run — all of which are in place. If a step starts failing, fix the code or the config, never weaken the workflow.
- **`security.yml`** — runs on every PR, on push to `main`, and weekly on a schedule:
  - **CodeQL** (JavaScript/TypeScript) for SAST.
  - **gitleaks** secret scanning over the diff — catches an accidentally committed `MONO_TOKEN` before it merges.
  - **`dependency-review-action`** on PRs, failing on high/critical severity (small dependency surface is itself a control here — prefer zero-dep implementations for crypto/HTTP where Workers' built-ins suffice).
  - **`npm audit --audit-level=high`** — same threshold, runs on every push too, as a matrix over **both** lockfiles (root and `app/`). `app/` has its own dependency tree; a new npm project anywhere in the repo must be added to that matrix, or its vulnerabilities stay invisible to CI while the build shows green. Pin a transitive fix with `overrides` in the relevant `package.json` so an upstream bump cannot silently revert it — a lockfile entry alone is not a guarantee.
  - **`wrangler.toml [vars]` lint** — fails the build if a `[vars]` key looks like a token/secret/key/password.

  **Never take `npm audit fix --force`'s advice at face value.** It optimizes for "no advisory matches", not for a working tree, and twice already it has proposed downgrading a direct dependency by a year to dodge a transitive CVE. It is a hint about *which* package is implicated, not a fix. Read the chain yourself (`npm ls <pkg> --all`) and look one level up: a newer version of the intermediate package has often dropped the vulnerable dependency entirely, and an `overrides` entry then fixes the real problem without losing any versions. Two examples from this repo:
  - `app/`: `"ts-morph": "^28.0.0"` — `braces` has no patched release at all (3.0.3 is both latest and vulnerable), so npm wanted `@shopify/ui-extensions` rolled back to 2025.8.0. `@ts-morph/common` 0.28 swapped `fast-glob` for `tinyglobby` and moved to `minimatch` 10, which removes `micromatch`/`braces` from the tree outright.
  - root (retired): `"undici": "^7.30.1"` — npm blamed `wrangler` and wanted 4.35.0, but every `wrangler` at the time shipped `undici` 7.29.1 because `miniflare` pinned it exactly, so no upgrade could reach the patched 7.30.1. The override was deleted once `wrangler` 4.171 started shipping `undici` 7.30.2 on its own — the lifecycle every override should follow.

  An override is a claim that a dependency still works at a version its parent did not choose, so prove it rather than trusting a green audit: build the thing that actually consumes it (`shopify app build` for `app/`, `wrangler dev` plus a `/health` request for anything under `miniflare`) and say in the PR what you ran. Revisit each override when upstream catches up — if the parent's own range would now resolve to a safe version, delete the entry instead of carrying it forever.

Branch protection on `main` should require every check from both workflows green before merge, with force pushes and deletions disabled — this repo has no staging environment fallback for a bad deploy touching real payments. Required approvals stay **off** while this is a one-person repo: GitHub forbids approving your own PR, so requiring a review would block every merge and push the owner into routine admin bypass, which is weaker than no rule at all. Turn approvals on the moment a second contributor joins, and leave "Do not allow bypassing" off until then so the owner keeps an emergency path.

## Conventions

- Amounts are **integers in kopecks**, always `ccy=980` (UAH only) — no float money math.
- Compute invoice amounts **server-side from the Shopify order** (Admin API); never trust a client-supplied amount.
- Every mono webhook handler must be idempotent against `invoice_id + status`, checked via `webhook_log`/current D1 status before acting.
- Any new secret goes through `wrangler secret put` and gets documented in PRD.md §14 — never inline it in a commit.
- When PRD.md's open questions (§15) get resolved during implementation (mono support confirms hold-receipt timing, exact `basketOrder.sum` semantics, etc.), update PRD.md itself, not just code comments.

## Code style (Node.js / TypeScript)

- **Tooling: Biome only** — one tool for linting, formatting, and import sorting; config lives in `biome.json` at the repo root. No ESLint, no Prettier. Wire the npm scripts at the Hono-skeleton step (PRD §16.1): `"lint": "biome ci ."`, `"format": "biome format --write ."`, `"typecheck": "tsc --noEmit"`, with `@biomejs/biome`, `typescript`, and `@cloudflare/workers-types` as devDependencies.
- **TypeScript strictness** — `tsconfig.json` is maximal: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `verbatimModuleSyntax`. Never weaken a flag to silence an error — fix the type. Banned: `any` (use `unknown` + narrowing), non-null assertion `!`, `@ts-ignore` (only `@ts-expect-error` with a reason), and `as` casts except where an external API leaves no alternative.
- **Promises** — every Promise is awaited, returned, or handed to `ctx.waitUntil()`; `noFloatingPromises` is an error. In Workers a dangling promise is silently dropped once the handler returns — on a webhook route that means a lost D1 write.
- **Naming** — files `kebab-case.ts`; functions/variables `camelCase`; types/interfaces `PascalCase` (no `I` prefix); module-level constants `UPPER_SNAKE_CASE`.
- **Modules** — ESM only; `import type` for type-only imports; named exports everywhere except `src/index.ts`, where the Workers runtime requires a default export with `fetch`/`scheduled`.
- **Errors** — no empty `catch`, never swallow an error; on money paths an error aborts the mutation (see Security → fail-closed).
- **Formatting** — 2-space indent, single quotes, semicolons, line width 100 — enforced by Biome, not by hand.

## Documentation & tooling

- **monobank acquiring reference** — this repo vendors Monobank's official AI-tools skill at [`.claude/skills/monobank-acquiring/`](.claude/skills/monobank-acquiring/) (source: https://monobank.ua/api-docs/acquiring/dev/ai-tools/docs--ai-skills), committed so every contributor and every Claude Code session gets it, not just one machine. It is the primary source for endpoint schemas, error codes, and webhook details — start from `SKILL.md` (index, common types, error codes, invoice statuses), then the per-section files: `invoice.md`, `webhook.md`, `payment.md`, `qr.md`, `wallet.md`, `merchant.md`, `statement.md`, `fiscal.md`, `quickstart.md`. `examples/<lang>/` has runnable single-file reference servers (Python/Node/Go/PHP/C#/Java) covering invoice creation, status polling, and webhook verification — useful for confirming behavior, but **do not port their signature-verification code as-is**: the Node.js example uses `crypto.createVerify` (Node's ECDSA verify accepts DER natively), which sidesteps the DER→P1363 problem entirely. This repo's Tech stack mandates `crypto.subtle` in Workers, where the DER→P1363 converter described in Architecture stays mandatory regardless of what the reference examples do. Fall back to the live docs (`api.monobank.ua/docs/acquiring.html`) only if the vendored skill is stale or silent on a field — and if it's out of date, re-sync it from the source URL above rather than patching around it. If you don't see `monobank-acquiring` in your available-skills list, it was added mid-session; it'll be picked up from the next session onward.
- **context7** — fetch current Hono / Cloudflare Workers / D1 API docs instead of relying on training data.
- **Shopify MCP connector / `shopify-plugin:*` skills** — use for Admin API calls (order tagging, `orderMarkAsPaid`, transactions) and for the Checkout UI Extension (Path A) / Offsite Payment Extension (Path B) scaffolding.

## Git & PR rules

**Commits**

- Never create commits automatically — commit only when the user explicitly asks.
- Never push, force-push, or run destructive git commands without explicit approval.
- Show `git diff` / `git status` and let the user review before committing.
- Write clear messages in Ukrainian: imperative mood, explaining *why*, not just *what*.

**Branching**

- Never commit directly to `main`.
- Use short-lived, focused branches: `feature-<slug>`, `fix-<slug>`, `chore-<slug>`.

**Pull requests**

- Create PRs with `gh pr create`, focused on *what* changed and *why*, in Ukrainian.
- Do not mention AI tools in the title/body, and do not add AI co-author or generated-by trailers to commits.
- Do not include change statistics or test-plan checklists.
