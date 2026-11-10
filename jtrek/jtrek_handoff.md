# HANDOFF

> **Written for the agent opening the next session: where the project stands and how it came to stand that way.** Nothing else earns a place here. The procedure for maintaining this file is [`jtrek/docs/closing-a-session.md`](jtrek/docs/closing-a-session.md), and instructions belong there rather than in this file.

---

## In flight

🔑 **The workstream is still how work is tracked, and application work is still paused** (owner, 2026-08-08). The store moved from the project's own `work_tracking/` scripts to jtrek on the branch `chore/jtrek-migration`, and `R-000454` records how, step by step. The old hand-off is kept at [`docs/archive/work_tracking/HANDOFF.md`](../docs/archive/work_tracking/HANDOFF.md). Records written before the move name the old paths, commands and plan section numbers, and the prose file of `R-000454` maps each one to its new name.

⚠️ **`R-0426`, which un-pauses application work, is the owner's and not a starting point.** The owner said yes to un-pausing on 2026-08-09 and no to tenancy T0, and the workstream that follows has not been named. Tenancy T0 is deferred rather than cancelled. Its plan is [`docs/planning/pending/tenancy-path-migration-plan-20260728.md`](../docs/planning/pending/tenancy-path-migration-plan-20260728.md), and its context is `R-0345`, `R-0346` and `R-0395`.

```bash
jtrek handoff        # open work, open questions, branch state, gates
```

## Start here

| Pick up  | What it is                                                     | Background |
| -------- | -------------------------------------------------------------- | ---------- |
| `R-0449` | audit the agent's project-status memories against the registry | —          |
| `R-0450` | make the pre-commit hook verify rather than repair             | `R-000454` |
| `R-0451` | replace `next lint` with ESLint, and resolve its two configs   | —          |
| `R-0452` | decide whether ESLint warnings fail the build                  | `R-0451`   |

The order is the one the old hand-off gave on 2026-08-13. ⚠️ **Do `R-0451` before `R-0452`**, because replacing the linter may change which rules run. `R-0450` met a second case during the migration: the hook's prettier rewrote the skills that jtrek generates, and `jtrek agent --check` then failed. `.prettierignore` now excludes them.

🔴 **`R-0348` is the last live gap.** The path that deletes an orphaned sign-in account has never been verified in production, and it is a PIPA path. Verifying it needs an identity that has never registered, and the proof is the user list in the Firebase Console rather than anything the app shows.

## What needs a person

**Regenerate this from the store.** `jtrek handoff` derives it as open `question` records, so anything that would be added here by hand belongs in a `question` record instead.

```bash
jtrek query --query "type = 'question' AND status = 'open'"
```

## Where things stand

- **The migration is on `chore/jtrek-migration`, which branches from `dev`, the project's main branch.** It is not pushed, and it merges into `dev` only on the owner's go-ahead. Count its commits with `git rev-list --count dev..chore/jtrek-migration`. The owner pushes. ⚠️ **Measure against `origin/main` rather than the local `main` ref**, which is stranded at `26b1879` (2026-03-16).
- **jtrek is installed globally as the release `v0.2.2`**, and CI installs the same tag. A newer release is adopted by the steps in jtrek's README, under "Moving a project to a newer release".
- **Gates.** The three jtrek gates, `jtrek check`, `jtrek build --check` and `jtrek agent --check`, passed on 2026-11-10. The application's gates were last run in full on 2026-08-08: `tsc` 0, smoke 39, unit 196, e2e 233 with 13 skipped and 0 failed, rules 86, scripts 23. ⚠️ **`npm run test:e2e` is a gate rather than an optional extra.** Run `export PATH=/usr/local/opt/openjdk/bin:$PATH` first, because bare `java` on this machine is a macOS shim with no runtime.
- ⚠️ **The untracked directory `.archify/` belongs to other work.** Do not sweep it into a commit.

## Where the deep detail lives

_Pointers. Stable; rarely needs touching._

| Question | Where |
|---|---|
| What is left to do, and what is done | the store — `jtrek query`, `jtrek handoff` |
| Why a decision went the way it did | the record's `note`, and its prose in `jtrek/records/` |
| What each part of the work is meant to achieve | [`jtrek/jtrek_plan.md`](jtrek/jtrek_plan.md) |
| How to use jtrek — the store, the CLI and the agent instructions | [`jtrek/docs/rules.md`](jtrek/docs/rules.md) |
