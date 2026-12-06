# Local patches

Specs for the fork's patch stack on `main-local-patched`. Each entry describes what a patch is **intended** to do — the behavior the stack must preserve after every rebase — not how the diff is written.

Each entry tells the pre-rebase review what to do with incoming upstream changes — its logical conflicts and mechanical conflicts (the terms are introduced in `.agents/skills/maintain-local-patches/SKILL.md`); keeps and removals are read off the intent.

The contract: every logical patch is one commit, and that commit includes the change to this file that specifies it. Entries are numbered in stack order, base first, and after every cycle they correspond 1:1 to `git log --oneline upstream/main..main-local-patched` — a commit without an entry, or an entry without a commit, is a broken stack. Housekeeping with no product change — spec or skill edits — updates the existing entry instead of adding one.

---

## 1. Fork bootstrap: trim `.github`, add the patch-stack tooling

**Intent**

- `.github` retains the minimum needed for a complete build: the main build workflow (the dispatch entry point) and every workflow reachable from it as a child. Currently `build.yml` → `buildluna.yml`. The kept set follows upstream's build structure wherever it moves.
- Trigger conformance: the main build is triggered only by `workflow_dispatch`; every child build is triggered only by `workflow_call`. Upstream's commented-out or extra triggers are not adopted.
- Supply-chain pinning: every remote `uses:` line in the kept workflows is pinned to the full 40-character commit SHA with the release version in a trailing comment (e.g. `actions/checkout@<sha> # v6.1.0`); tag references are not adopted. Local `./.github/workflows/…` references stay unpinned.
- Everything else under `.github` stays out: issue templates, FUNDING, the `.github` READMEs, and any workflow not reachable from the main build are removed on every rebase.
- The maintenance protocol — adding patches and rebasing — lives in `.agents/skills/maintain-local-patches/SKILL.md` (OpenCode discovers `.agents/skills/` natively), so any agent working in this repo follows the same procedure. Content evolution of that skill is part of this patch's intent, not a new patch.
- The critique guardrail — the `critique` subagent defined in `.opencode/agents/critique.md` — reviews every patch change before it is committed. Its definition is part of this patch's intent, like the skill.
- The machine-privacy rule — `AGENTS.md` at the repo root instructs every agent working here to keep this machine's environment out of anything that leaves it (committed files, commit messages, issues, pull requests). Its content is part of this patch's intent, like the skill; the critique agent checks every changed file against it.
- Exclusive ownership: `.agents/`, `.opencode/`, `AGENTS.md`, and `LOCAL_PATCHES.md` are fully controlled by this patch. Later patches never modify the first three; `LOCAL_PATCHES.md` carries only the patches' own spec edits. If upstream introduces any of these files, this patch removes them on replay and only this patch's versions remain.

**Logical conflicts**

- A trigger appears on the main build other than `workflow_dispatch` (e.g. upstream re-adds `pull_request`), or on any reachable child build other than `workflow_call` → **adapt** (remove the trigger, folded into this patch).
- Content appears under the owned paths that this patch does not carry — upstream introduces a file under `.agents/`, `.opencode/`, or adds `AGENTS.md` or `LOCAL_PATCHES.md` → **adapt** (remove it, folded into this patch; only this patch's versions remain).
- A remote action is referenced by tag or a pinned reference is re-tagged/version-bumped → **adapt** (resolve the referenced version to its commit SHA and pin it with the version comment, folded into this patch).
- A complete build stays reachable but breaks as the dispatch target — e.g. the main build loses `workflow_dispatch` → **adapt** (re-add it, folded into this patch).
- No complete build remains reachable through `.github` workflows → **obsolete** (stop for instructions; the only stop for this patch).

Everything else under `.github/` is decided by the intent; the review sorts it rather than asking.

**Mechanical conflicts**

- Upstream edits a file this patch deletes → keep it deleted (`git rm`, continue).
- Upstream edits the trigger block this patch deleted from `build.yml` → keep this patch's side (dispatch-only; the trigger lines stay deleted), folding in upstream's edit only where a logical conflict above calls for adaptation.
- Upstream adds a file at a path this patch also creates (`AGENTS.md`, `LOCAL_PATCHES.md`, or under `.agents/`, `.opencode/`) → keep this patch's version.
- Upstream edits a pinned `uses:` line (version bump, action swap) → take upstream's reference and re-pin it to that version's commit SHA with the version comment.

**Verified by**

- `git ls-files .github/` lists exactly the workflows reachable from the main build (follow `uses: ./.github/workflows/…` from the entry point; currently `build.yml` → `buildluna.yml`).
- The main build declares exactly `workflow_dispatch`; every reachable child build declares exactly `workflow_call`.
- Every remote `uses:` line in the kept workflows is `owner/action@<40-hex SHA> # <version>`; no tag references remain (local `./.github/workflows/…` references excluded).
- `.agents/skills/maintain-local-patches/SKILL.md` and `.opencode/agents/critique.md` exist and are discoverable by OpenCode.
- `AGENTS.md` exists at the repo root and carries the machine-privacy rule.
