---
name: maintain-local-patches
description: Maintain the fork's patch stack. Use when asked to add or change a local patch, sync with upstream, rebase or update the patch stack, or resolve patch-stack rebase conflicts.
---

# Maintaining the local patch stack

This fork exists to carry a patch stack over an upstream that rewrites history often. One branch holds the stack, one branch mirrors upstream, CI is manual-dispatch only, and the user holds the dispatch. Two tasks exist — adding a patch, and rebasing onto upstream — after the setup below.

## Setup

| Thing | Role |
| --- | --- |
| `origin` | The fork; pushes go here. |
| `upstream` | The real project (`HIllya51/LunaTranslator`). Fetch-only — its push URL is deliberately invalid; a push reaching it means the remote config changed: stop and report. |
| `main` | The mirror: upstream content only. All work happens on the stack. |
| `main-local-patched` | The patch stack: every commit in `stack-base..main-local-patched` is ours. |
| `stack-base` | Local tag: the upstream tip the stack currently sits on. Ranges are computed from it. |
| `LOCAL_PATCHES.md` | The spec: each patch's intent, logical conflicts, mechanical conflicts, and verification. The authority in the pre-rebase review and when resolving conflicts; kept 1:1 with the stack's commits. |
| `critique` | The guardrail subagent (`.opencode/agents/critique.md`). Reviews a pending patch change before its commit; returns PASS or findings. |

Upstream rewrites SHAs, so ranges come from `stack-base` alone — `git merge-base` and implicit fork points are wrong here.

A 403 "Resource not accessible by integration" from `gh` or a push means the credential lacks a scope — stop and ask the user; the scopes are their decision. Do not switch credentials or work around it.

The contract lives in the header of `LOCAL_PATCHES.md`.

## Two kinds of conflict

A **mechanical conflict** is one git reports: both sides changed the same text, the rebase stops, and it is resolved with the patch's `LOCAL_PATCHES.md` entry as the authority. A **logical conflict** is one git cannot see: the change applies cleanly and still breaks what a patch is for — a file arrives where the patch demands absence, something the patch depends on disappears, an adopted file crosses a line the spec draws. Mechanical cleanliness proves nothing, which is why the rebase reviews the incoming diff against each entry's spec before it runs.

The response to a clash follows one standing rule: **is the intent still achievable without sweeping changes to the patch?** Yes → change the patch to achieve the intent (**adapt**). No → part of the patch is obsolete, and the cycle stops for instructions. Stopping is the rare outcome, not the default.

## Critique gate

The `critique` subagent sits between a patch change and its commit. Open one critique per patch, with two facts: what to review — the working tree, the staged changes, or one commit — and which case it is — a new patch, an amendment, or a rebase resolution. Fix every finding and send the patch back to the same critique, so it reviews each fix against its own findings; commit only after its PASS. A new patch opens a new critique — each review judges one patch, with no other patch's findings in view. (Mechanically: the dispatch returns a session id; pass it back to continue the same critique, omit it to start a new one.)

An intent/implementation disagreement is not settled by iteration alone. First look for the user's guidance: the request behind the change, an earlier instruction, or the approved intent. Guidance present → apply it, fix the side it rules out, and re-critique. No guidance → the choice belongs to the user: stop and ask which side is authoritative, or what the intent should become.

An inability report — the critique says it could not do its job completely — is never acted on: stop and ask the user.

## Adding a patch

1. **Spec first.** Draft the patch's entry in `LOCAL_PATCHES.md`: intent (the behavior to preserve, not the diff), logical conflicts (the ways upstream can clash with the intent while applying cleanly), mechanical conflicts, and **Verified by** checks. Work the intent out with the user when it is unclear.
   Done when the entry covers all four parts.

2. **Implement.** On `main-local-patched`, build the change — one concern per patch.
   Done when the change is complete and the working tree holds exactly it.

3. **Critique.** Run the critique gate on the working tree — case: a new patch, or an amendment.
   Done when the critique returns PASS.

4. **Commit together.** One commit containing the patch and its spec entry; untracked files are part of it.
   Done when `git log --oneline stack-base..HEAD` has grown by the commits added and each has its entry (1:1).

5. **Verify.** Run the new entry's **Verified by** checks, plus any earlier entries' checks the change could affect.
   Done when every check passes. A failure is fixed, or the patch is reworked with the user, before proceeding.

6. **Push.** `git push --force-with-lease origin main-local-patched`.
   Done when the remote tip matches `HEAD`.

7. **Report.** What the patch does, its spec entry, the push. Validation is the user's dispatch (Actions tab → the main build workflow → ref `main-local-patched`).
   Done when the report is delivered.

## Rebasing onto upstream

Run every step in order; each states when it is done. Resuming after an interruption: the `stack-base` tag survives, `git reflog` recovers the pre-rebase tip, and already-made commits are visible in `git log`.

1. **Preflight.** `git status --porcelain` empty, on `main-local-patched`, `git rev-parse -q --verify stack-base` succeeds. Record `OLD_TIP=$(git rev-parse HEAD)` before mutating anything.
   Done when all three hold and `OLD_TIP` is recorded.

2. **Fetch.** `git fetch origin && git fetch upstream`.
   Done when both remote-tracking refs are fresh.

3. **Spec review of the incoming diff.** `git diff --name-status stack-base upstream/main` lists every incoming content change — a tree diff, immune to upstream's SHA rewrites. Give every path a verdict from the spec — keeps and removals read off the entry's intent, clashes from its logical-conflict list: a **keep** (inherit as-is), a **remove** (record the path; folded into the owning patch), an **adapt** (record the change that restores the intent; folded into the owning patch), or an **obsolete** patch (stop for instructions). Where the spec conditions the verdict on the edit's content, read the actual diff with `git diff stack-base upstream/main -- <path>` before ruling.
   Done when every incoming path has a verdict. An obsolete patch → stop and ask the user; nothing has been rewritten or pushed.

4. **Sync the mirror.** `git push origin +upstream/main:main`.
   Done when `git rev-parse origin/main` equals `git rev-parse upstream/main`.
   A ref copy of upstream, content-identical by construction — the force is always safe, and it absorbs upstream rewrites plus anything stray on the fork's `main`.

5. **Rebase.** `git rebase --onto upstream/main stack-base main-local-patched` — run with `-i`, marking the owning patch `edit`, when the review recorded removals or adaptations; plain otherwise. At the edit stop apply them (`git rm <paths>` for removals, the recorded edits for adaptations, then `git commit --amend`), then `git rebase --continue`.
   Done when `git log --oneline upstream/main..HEAD` lists exactly the stack's patches and every recorded removal and adaptation is folded in. Conflicts → playbook below; the patch's `LOCAL_PATCHES.md` entry is read before resolving. A patch that stopped on a conflict, or carries a recorded removal or adaptation, runs the critique gate before it is finalized — case: a rebase resolution, on the staged changes; PASS, then `git commit --amend` / `git rebase --continue`. A patch that replays cleanly with nothing recorded moves on without review.

6. **Spec sync.** If the rebase dropped patches (merged upstream), remove their entries and amend the removal into the topmost surviving patch commit — the contract forbids a spec-only commit, and its housekeeping rule puts spec edits into an existing one. Done when `LOCAL_PATCHES.md` entries correspond 1:1 to `git log --oneline upstream/main..HEAD`.

7. **Range-diff gate.** `git range-diff stack-base..$OLD_TIP upstream/main..HEAD`. Every patch gets a verdict: unchanged, evolved as expected (a folded removal or adaptation reads as evolved — that verdict is expected), or dropped because upstream merged it (a drop is a win — record it). Anything unexplained → stop and report; do not push.
   Done when every line has a verdict.

8. **Verification gate.** Run every entry's **Verified by** checks in `LOCAL_PATCHES.md`. A check that fails because a recorded removal or adaptation was missed → fold it in (edit/amend the owning patch). A check that fails for any other reason → stop and ask the user.
   Done when every check passes.

9. **Push.** `git push --force-with-lease origin main-local-patched`.
   Done when the remote tip matches `HEAD`.

10. **Move the tag and report.** `git tag -f stack-base upstream/main`. Local only; do not push tags. Then report: the range-diff verdicts, any adaptations and dropped patches, the spec sync, the push, and anything the user must act on (such as a dispatch entry point that followed an upstream rename).
    Done when the tag moved and the report is delivered.

The agent's part ends at the report.

## Conflict playbook

This playbook carries only the rules every patch shares; a resolution specific to one patch lives in that patch's entry in `LOCAL_PATCHES.md`.

- **The spec is the authority.** Before resolving a conflict on a patch, read its entry in `LOCAL_PATCHES.md` and resolve toward the stated intent; the pre-rebase diff is only a hint.
- **Version bumps and generated files**: take upstream's side, re-apply only what the patch itself changed.
- **A patch upstream merged**: `git rebase --skip`, then remove its entry in the spec-sync step.
- **A patch that no longer fits anything**: resolve minimally so the stack still builds, and flag it in the report for the user to drop or rewrite.

