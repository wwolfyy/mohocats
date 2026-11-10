# 산냥이집냥이 (mohocat) — Agent Guide

> Context for AI coding agents working in this repo. (Consolidated from the former
> `.github/copilot-instructions.md` + `.github/instructions/.instructions.md`.)
> `CLAUDE.md` is a symlink to this file.

## First action in a new session

**Run `jtrek start` and follow
[`jtrek/docs/opening-a-session.md`](./jtrek/docs/opening-a-session.md), without being asked.**
The owner should not have to say "pick up the hand-off" at the start of every session. The
command reads the store, the hand-off in [`jtrek/jtrek_handoff.md`](./jtrek/jtrek_handoff.md)
and the plan, and it ends with a recommendation that the owner answers. Nothing is checked out
until the owner has chosen.

Everything below is orientation to read on demand.

## Project Overview

This is a Next.js 14 (App Router, TypeScript strict) multi-tenant platform for tracking
mountain cats with a Korean UI ("계양산 고양이들"). Data, auth, and image hosting run on
**Firebase**; the app is deployed to **Vercel**. The codebase is **multi-tenant** (M1–M8
complete): one Firebase + one Vercel project serve every mountain, the active tenant is
resolved **per request by Host** (production subdomains, `/{id}` path in dev/preview), every
content doc carries a `mountainId`, and per-mountain config/theme/features come from
`config/mountains/mountains.json`.

## Where things live (orient here first)

**Two parts, and the distinction is the point.** [**§A — Tracking work**](#a--tracking-work)
is the live state: what is open, what was decided, what changed. It is a **store**, and it is
written to. [**§B — Reference**](#b--reference) is what the codebase already knows about itself.
It is read. **If you are about to write something down, it belongs in §A** unless it is a
durable explanation of how the system works.

> ⏸️ **Application work is still PAUSED** (owner, 2026-08-08). The record `R-0426` un-pauses it,
> and it waits on the owner, because the workstream that follows has not been named. Removing
> this notice is that record's job, not a side effect of some other change.

---

### A — Tracking work

**Work is tracked with jtrek in [`jtrek/`](./jtrek), one record per item.** A bug fixed, a change
made, a decision reached, a new task and an owner question are each one record, and its `type`
field says which. The section "Tracking work — jtrek" at the end of this file states the loop and
the four rules. `jtrek agent install` generates that section, so it is not edited by hand. The
rules are explained in [`jtrek/docs/rules.md`](./jtrek/docs/rules.md), and what a record is, field
by field, is in [`jtrek/docs/schema.md`](./jtrek/docs/schema.md). This section adds only what is
particular to this project.

- **[`jtrek/registry.md`](./jtrek/registry.md)** is the view for people: open work, parked work
  with its reason, and every record. ⚠️ **It is generated, so it is never edited by hand.** CI
  fails if it does not equal the store.
- **[`jtrek/jtrek_plan.md`](./jtrek/jtrek_plan.md)** holds the prose that crosses workstreams, and
  the sections that records name in their `plan` field. Each section is named by a slug, such as
  `mobile-ux`, which begins its heading. Its snapshot table is an index of status and of where to
  read more, rather than the narrative itself.
- **The store lived in `work_tracking/` until it moved to `jtrek/` on 2026-11-09.** The old
  scripts, tests, schema, `SCHEMA.md`, `WORKFLOW.md`, `HANDOFF.md` and the `/handoff` skill are
  kept unchanged in [`docs/archive/work_tracking/`](./docs/archive/work_tracking). Records written
  before the move still name those paths, the old commands such as
  `node work_tracking/scripts/checkout.js`, and plan sections by number, such as `§10d`. The store
  is append-only, so those records keep the old names. The prose file of `R-000454`,
  [`jtrek/records/R-000454.md`](./jtrek/records/R-000454.md), maps each old name to its new one.
- **The size budgets of the old tooling were archived with it**, and nothing enforces them now.
  A long narrative still belongs in a record's prose file rather than in the hand-off.

⚠️ **Do not add entries to `log/DEBUG_LOG.md`, `log/FEATURE_MOD_LOG.md` or
`docs/planning/BACKLOG.md`.** All three are **stubs** — their content is in the registry, and
each stub says so at the top. A bug fix is a record with `type: bug`; an intentional change is
`type: change`; a deferred gap is `status: deferred` with its reason in `note`. **Nothing
moves between files any more** — a status change is a field, so the old "move the item and
delete its origin in the same change" rule no longer applies to anything.

---

### B — Reference

What the codebase knows about itself. Check here before re-deriving context from scratch — but
⚠️ **nothing here tracks state**; if what you found is a status, it is stale by definition and
§A is authoritative.

- **`docs/codebase/`** — per-domain deep dives (auth, permissions, services, API routes,
  admin, media, map, multi-tenant, deployment) with diagrams and **watch-outs**. Start at
  `CODEBASE_OVERVIEW.md`. _(Snapshot docs — verify against code before trusting specifics.)_
- **`docs/design/`** — design source-of-truth + redesign plan/tasks.
- **`docs/manuals/`** — **manuals**: `admin-manual/` (operator-facing how-to for the
  `/admin` CMS — content link tokens, cat/post fields, config & ops) and `deployment/`
  (how deploys work + new-mountain provisioning). Distinct from `docs/codebase/` (how
  it's built) — manuals are "what do I click/type to do X."
- **`docs/planning/pending/` and `completed/`** — companion plans for a single workstream,
  too long to be a record. Records point at them by `detail_ref`. A doc moves to `completed/`
  when its own status line says it is done.
- **`docs/handoff/archive/`** — every frozen hand-off, including the 3,396-line living document
  this structure replaced. History, not state. ⚠️ **Some of its internal links no longer
  resolve** — these files have been relocated twice and were never repointed.
- **`log/doc_updates.log`** — codebase-doc refresh runs. The only live file left in `log/`; its
  two `.md` neighbours are stubs.

## Working Agreements

- **Don't make code changes unless explicitly requested.** A question is not a request to
  change code — answer it first.
- **Reuse before writing.** Prefer existing modules, components, classes, and functions
  over new code blocks for the same need.
- **Separation of concerns.** Each module/component should hold a single responsibility (or
  one group of closely related ones).
- **Ask before committing.** Make the edits, run the gates, summarize what's staged — then wait
  for a go-ahead before `git commit` (and before pushing). **Application gates:**
  `npx tsc --noEmit` + `npm run test:smoke`. **jtrek's three gates run before every
  `jtrek checkin`:** `jtrek check`, `jtrek build --check` and `jtrek agent --check`. The old
  `link-check.js` checked the links in every tracked `.md` file, and it was archived with no
  replacement, so a change that moves a file has its links checked by hand. The record for the
  work goes in the **same** change, as §A says.
- **Error handling (per the repo owner's global conventions):** `try/catch` that **logs and
  re-raises** — never silently swallow errors or add fallbacks unless asked. Don't log
  secrets or PII.

## Core Architecture Patterns

### 1. Data Flow — live Firestore via the service layer

- **The app reads Firestore live**, through the service layer — there is **no** static-data
  read path and **no** Cloud Storage data serving.
- **Home page is a Server Component** (`src/app/page.tsx`): it `await`s **points and cats
  together** server-side (`getAllPoints()` + `getAllCatsServer()`) and passes them to the
  client map as props. It sets `export const revalidate = REVALIDATE_SECONDS` (3600s / 1h) —
  so it's **ISR, not baked-at-build**: a Firestore point-coordinate or cat edit reflects
  **without a redeploy** (≤1h via the time backstop; admin **cat** edits also fire on-demand
  `revalidatePath('/')` for an immediate refresh — point edits rely on the ≤1h backstop).
- **§7a "bake the data layer" is done for the landing map**: cat avatars are server-read and
  baked into the render, so the map makes **zero client Firestore queries** for avatars —
  `MountainViewer` receives `catsByPoint` as a prop and no longer calls `getCatsByPointId`
  after hydration. (`thumbnailPreloader` remains for image preloading.)
  - **Config knobs are a different mental model — still baked.** `mountains.json` (theme,
    features, `map.*`) is a static import, so those change **only on redeploy**; Firestore
    data (points/cats) is ISR-fresh per above.
- **Build assets**: `scripts/maintenance/fetch-static-assets.js` downloads cat thumbnails
  from Firebase Storage into `public/` at build time. ⚠️ **About photos are no longer baked**
  (2026-08-02) — they serve live from Storage, keyed on the filename in the CMS record
  (`about_content/{mountainId}`); the whole about page is CMS-authored, with **no** `about`
  block in `mountains.json`.

### 2. Multi-Tenant Configuration System

- **Mountain configs**: `config/mountains/mountains.json` defines per-mountain settings
  (public branding/theme/features/social/`domains`/`storagePrefix`/`hidden`); secrets come from
  env and are merged in. A new mountain is also added to `config/permissions.json`'s `mountains`
  block (kept coherent).
- **Host resolution**: the active tenant is resolved **per request by Host** via each
  mountain's `domains` (`src/lib/tenant.ts` + middleware), with a `/{id}` path fallback for
  dev/preview. `MOUNTAIN_ID` (or `NEXT_PUBLIC_MOUNTAIN_ID`) is only the **default** fallback,
  not a selector.
- **Config utils**: `src/utils/config.ts` provides `getMountainConfig()`,
  `getDefaultMountainId()`, `getPublicMountains()`, `isFeatureEnabled()`, etc.; tenant
  resolution helpers live in `src/lib/tenant.ts`. Import mountain context from here — never read
  `process.env.MOUNTAIN_ID` directly.
- **Theme is GLOBAL, not per-tenant (owner decision 2026-08-05 — supersedes M8).** Every
  mountain uses the same colors; `mountains.json` has **no `theme` block** and there is no
  per-tenant color knob. Values live in **`tailwind.config.js` only** (`docs/design/design.md`
  is intent-and-usage, and defines no values). `globals.css` declares
  `--color-primary: theme('colors.brand.DEFAULT')`, resolved at **build** time — the variable
  exists so non-Tailwind CSS (`<style jsx global>`, `.dsg-*`, Leaflet) can reach the same
  value, not as a second definition. ⚠️ **Never inline a brand hex** in a component, in
  `globals.css`, or as a `var()` fallback.
- **Default**: an unmapped host or missing env falls back to `'geyang'`.

### 3. Service Layer Abstraction

- **Factory pattern**: `src/services/index.ts` exports service getters (`getCatService()`,
  `getPointService()`, `getImageService()`, …).
- **Interface-based**: services implement interfaces from `src/services/interfaces.ts`.
- **Firebase implementation**: all services currently use Firebase, abstracted for future
  backends and per-mountain DB separation.
- **Lazy singletons**: each getter instantiates and caches on first use.

## Key Development Workflows

### Build Process

- `npm run build` (and `vercel-build`, what Vercel runs) is **not** a bare `next build` — it
  runs `scripts/maintenance/fetch-static-assets.js` first to download cat thumbnails from
  Firebase Storage into `public/`. Other scripts are in `package.json`.

### Admin CMS Access

- Navigate to `/admin` for the Cat Management System (gated by `AdminAuth`).
- Direct Firestore-backed editing of cats, media, posts, announcements, members/roles, and
  the about-page content — no Google Sheets dependency.

## Project-Specific Conventions

### Cat Data Structure

- `dwelling`: current location point ID
- `prev_dwelling`: previous location point ID
- Categorized as "현재 거주 중" (current) or "예전에 거주" (former)

### Image Optimization

- **Next.js `<Image>` optimization enabled** (WebP/AVIF, 1-year TTL) — works on Vercel.
- **Firebase Storage domains** whitelisted in `next.config.js` (`remotePatterns`).
- **Thumbnail preloading**: `src/services/thumbnailPreloader.ts`.

### Styling Conventions

- **TailwindCSS**, utility-first (tokens in `tailwind.config.js`).
- **Korean-first UI**: user-facing text should be in Korean (해요체 for friendly copy).
- User-facing modals use the shared `ui/Modal` system — don't hand-roll new modal shells.

## Deployment Architecture

### Vercel (the only target)

- Next.js-optimized hosting with full SSR/SSG + image optimization.
- **Deploy = `git push`** (Vercel Git integration): Production = `main`, Preview ("staging")
  = `dev`. There is no deploy command. See `docs/manuals/deployment/README.md`.
- **Env vars are managed by hand in the Vercel dashboard** (Production + Preview), not by IaC.
- _Terraform is **parked/not in use** — the config lives under `_infra/_terraform/`
  (underscore = stale) as a blueprint for a possible future (multi-tenant / DR). Do not treat
  it as the live deployment path._
- _Cloud Run, the home-server Docker path, and Firebase Hosting were removed in the
  deployment cleanup — do not reintroduce them._

### Firebase Integration

- **Firestore**: primary database (read live via the service layer).
- **Firebase Auth**: email/password, phone (SMS), Kakao OIDC.
- **Firebase Storage**: image hosting with CDN; CORS configured.
- **Firestore rules** still deploy to Firebase via the CLI
  (`firebase deploy --only firestore:rules`); `firebase.json` is trimmed to the `firestore`
  block.

## Environment Variables

- **See [`.env.example`](./.env.example)** for the full set (Firebase, YouTube OAuth, Kakao,
  SMTP, `SERVICE_ACCOUNT_KEY`). `MOUNTAIN_ID` is optional and only the **fallback** tenant
  (defaults to `geyang`) — never a selector; see §2 above.

## Testing & Debugging

- **Smoke suite**: `npm run test:smoke` (`tests/smoke/`) — structural regression net; keep
  it green when refactoring.
- **Migration scripts**: `scripts/migration/` for one-shot data updates. Dry-run by default
  (`APPLY=true` to write). Those with emulator coverage are tested by
  `npm run test:scripts` (`tests/scripts/`, `vitest.scripts.config.ts`) — the third
  emulator-backed suite alongside `test:rules` and `test:e2e`, and like them **excluded from
  `npm test`**, so a script regression is caught only in its own CI job.
- **Permission inspection**: `PermissionDebug.tsx` (dev-only) resolves a user's effective
  permissions.
- **Recording a fix**: after fixing a bug whose root cause was non-obvious, write a **record**
  with `type: bug` — symptom, root cause, fix, and how it was verified — so the reasoning
  survives without re-reading the diff. An intentional change (enhancement, small fix, removal)
  is `type: change`. ⚠️ **Not `log/DEBUG_LOG.md` or `log/FEATURE_MOD_LOG.md`** — both are stubs
  now; see the orientation section above.
- **Before you look for a prior sighting of a bug**, query the store rather than grepping the
  logs, with `jtrek query --query "type = 'bug'"`. Rule R3 in the section "Tracking work — jtrek"
  at the end of this file says why.

## Anti-Patterns to Avoid

- ❌ Direct Firebase calls in components (use the service layer)
- ❌ Reading `process.env.MOUNTAIN_ID` directly (use `@/utils/config`)
- ❌ Hard-coded mountain configs (use the config system)
- ❌ Reintroducing Cloud Run / Docker / Firebase Hosting / a Cloud Storage data path
- ❌ English text in user-facing UI (Korean-first platform)

<!-- jtrek:begin — generated by jtrek 0.2.2; edit jtrek's rules/, not this block -->

## Tracking work — jtrek

**jtrek tracks a project's work in the project's own repository.** It has three parts: an append-only store of records held under version control, a command line tool that is the only thing which writes to that store, and a set of generated instructions, session procedures and skills that teach an agent to use both.

@jtrek/docs/rules.md

**Work is tracked in [`jtrek`](jtrek) and the rules are in [`jtrek/docs/rules.md`](jtrek/docs/rules.md). Read that file before writing anything to the store.** The line above imports it for agents that support imports; if you cannot see its contents, open it.

The loop is `jtrek query` → `jtrek checkout` → edit `work.json` → `jtrek checkin` → `jtrek build`. Four rules govern how it is used, and no code checks any of them, so they hold only while the agent reading them obeys them:

- **R1** — jtrek writes the registry, and a person never does. ⚠️ **Never hand-edit `registry.ndjson`.** Fix a mistake by adding the next revision, rather than by editing the row that was wrong. To add an item while a checkout is already open, append it to `work.json`; you do not need to check in first. ⚠️ **A record that already EXISTS is never appended by hand** — check in the work in hand, then check that record out and write the new information into it.
- **R2** — do not check in until the work is finished, prose file included. `jtrek checkin` writes a new version of the row, and nothing versions the prose file.
- **R3** — read the store with `jtrek query`; never `grep` it. `jtrek query` reads and writes nothing; `jtrek checkout` takes the work.
- **R4** — what you find gets its own row, in the same check-out/check-in loop as the work. Information that is not in a row cannot be found by `jtrek query`. A finding you are not going to act on is still a row. ⚠️ **`jtrek query` the whole store before writing a new row** — the records you have checked out are only some of them, and a duplicate can only be superseded, never removed.

⚠️ **`work.json` is gitignored — never commit it, and do not delete it after a check-in.** ⚠️ **`registry.md` is generated** — run `jtrek build` and commit the result when a record changes.

Opening a session: run `jtrek start` and follow [`jtrek/docs/opening-a-session.md`](jtrek/docs/opening-a-session.md) — decide what to work on from evidence, and take nothing until the owner has chosen. Closing a session: run `jtrek handoff` and follow [`jtrek/docs/closing-a-session.md`](jtrek/docs/closing-a-session.md). Stopping at the hard threshold: follow [`jtrek/docs/session.md`](jtrek/docs/session.md). ⚠️ **`in-progress` means a session ended with that record unfinished**, rather than a resting state for work in hand. What the work is for: [`jtrek/jtrek_plan.md`](jtrek/jtrek_plan.md), one section per `plan` value, progress derived from the records rather than written there. Writing or revising the plan: follow [`jtrek/docs/planning.md`](jtrek/docs/planning.md). Writing code: follow [`jtrek/docs/writing-code.md`](jtrek/docs/writing-code.md). A term that will not resolve: [`jtrek/docs/glossary.md`](jtrek/docs/glossary.md) defines the terms these documents use, alphabetically, for looking up rather than reading through.

**jtrek was called jtrack until 2026-10-29.** An older record may use `jtrack` for this tool, and a command it writes as `jtrack checkin` is run today as `jtrek checkin`. The flag `--from-jtrack` of `jtrek migrate` keeps the old name. The npm package called `jtrack` is an unrelated tool, so do not install it.

<!-- jtrek:end -->
