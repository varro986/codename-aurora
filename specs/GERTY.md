# GERTY

The guardian's report: findings of the review of 30/10 16:06, most severe first. For each one the owner chooses:
**integrate** (it enters the norm) or **rectify** (the project goes back to the norm); the recommended choice comes
first. Read it on re-entering, apply the choice, remove each finding once settled; delete the file when empty.

| File | Problem | Choice |
|---|---|---|
| `covenant.ps1` | A stray file at the root with a session resume command: not in the layout, not ignored, so "commit everything" would publish it | rectify: remove it from the repository folder before staging; it is a machine note, not a tool |
| `.claude/settings.json` | Differs from the shared model: it asks before every commit (the norm allows commits on an own branch freely) and does not ask before `git merge` (the norm wants merge only on the owner's order); still untracked | rectify: copy the model as it is and commit it with this branch |
| `plan.md`, tasks | No task status: T0 is done and T7, T8 have stubs on disk, but the plan does not say it; no end-of-session report (tasks done, checks run, open questions) | rectify: a Status column in the tasks table, and the session report in the pull request description |
| `.github/workflows/` | Two Dependabot pull requests waiting (checkout 7, gitleaks-action 3); the CI job on pull requests is in place | owner: merge them |
| `AGENTS.md`, norm blocks | The common and product blocks are an intermediate version, different from the current source; committed as they are by owner's choice | rectify: GERTY re-syncs them from the source with its own pull request after this branch is pushed |
| branch `norm/lean-3010` | Local branch with no commits beyond `main`, left from the earlier split | rectify: delete it (owner) |
| `src/` settings | Configuration validated at start-up: raw strings parsed into types, one message per wrong key | integrate: "configuration is validated at start-up, one error per key" in the common rules |
| build files | Warnings as errors, latest recommended analysis, versions in one file, SDK floor and test runner in `global.json` | integrate: "reproducible builds" in the common rules, Technologies |
| `tests/targets/` | End-to-end tests run against known sample applications, never real ones | integrate: synthetic targets in the common rules, Testable |
| `spec.md`, `plan.md` | A "From:" line on top (IDEA-n, ADR, README) makes idea-to-feature traceable by a tool | integrate: in the product rules, checked by the guardian |
| `tools/rename-product.ps1` | Dry run by default, idempotent, checks every target before writing, usage on top, Pester on throw-away repositories | integrate: the model of a tool; a candidate for the shared product |
