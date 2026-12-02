---
description: Letta Cloud agent-state git (origin) can reset to a fresh Initial-commit lineage with no common ancestor vs the stale bonker local MemFS clone; push fails non-ff. Diagnose before reconciling, never force-push or pull-rebase, graft the single new file, ask Jae which tree is canonical.
---
# Gotcha — memory git remote divergence (Cloud `origin` reset vs. stale local clone)

## The failure mode
Letta Cloud's agent-state git (`origin` = `api.letta.com/v1/git/<agent_id>/state.git`) can get **reset to a fresh "Initial commit" lineage** that has NO common ancestor with the bonker local MemFS clone. Found 2026-12-01: origin tip was "Initial commit" (17:10:44 MST) holding a 276-file tree with the *newer* persona, while local was a 104-file *older* tree — only ~6 files shared, all differing. `git push` to origin fails **non-fast-forward** (not a normal rebase-catch-up).

## What I got wrong
Ran `git pull --rebase origin master` on the diverged remote → it tried to replay **274 local commits** onto the unrelated lineage and stopped in a mid-rebase conflict state (274 commits remaining). Recovered with `git rebase --abort`. **Rule: if `git push` is rejected non-ff AND the remote has a "Initial commit" tip you don't recognize, STOP — do not `pull --rebase`. Inspect first.**

## Diagnosis checklist (before touching anything)
1. `git merge-base HEAD origin/master` → empty = unrelated histories.
2. `git ls-tree -r origin/master --name-only | wc -l` vs local → wildly different counts.
3. `git log -1 --format="%ci %s" origin/master` → tip subject + date. A lone recent "Initial commit" = Cloud state reset.
4. `git cat-file -e origin/master:<path>` → confirm what I'm about to add is absent from origin.
5. Check both remotes: `git ls-remote origin master` / `git ls-remote github master`.

## Safe resolution (do NOT force-push, do NOT merge unrelated histories)
- My new file is preserved on the **github backup remote** — nothing is lost even if origin is wrong.
- Graft just the one new file onto origin's live lineage: `git checkout -b graft origin/master` → `git show <localsha>:<path> > <path>` → `git add` + commit. Push only after the human confirms origin is canonical.
- **Ask the human which tree is canonical** (Cloud origin vs. bonker local) before reconciling. Two divergent "selves" are not something to auto-merge.

## Local-clone staleness is the root risk
The bonker MemFS clone can drift far behind what Letta Cloud actually runs (my compiled system prompt came from the *newer* 276-file tree, but local was the 104-file one). **After any memory commit, verify the working-tree file count and persona match what you actually run** — a 100-file clone serving a 270-file agent is a red flag. (Origin state-reset itself still unexplained — possible `letta teleport`/reprovision or the 10-26 memory-consolidation work; pending Jae.)
