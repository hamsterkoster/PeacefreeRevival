---
name: finish-step
description: End of a build step or session in this project. Use when the user says the step is tested, the test passed, it works, or similar, or says "commit". Updates the docs, gives the commit message, and commits only this session's files when the user says "commit" (in a worktree: when it is tested). Not when only part of a test checklist passed.
---

# Finish a step

Phase 1 runs when the user says the whole step is tested. Phase 2 runs when the user says "commit" (for a check-in commit in the middle of a step, skip phase 1, but still follow "Last line of the commit message"). In a worktree (the branch isn't main), "tested" is also the "commit": run both phases without waiting.

The to-dos are GitHub issues: read ~/.agents/skills/build-issue/github-tracker.md (statuses, comments, closing lines) and docs/tracker.md if this chat hasn't yet. `tracker.py` below is the script it describes. The issues are public.

## Last line of the commit message (every commit)
After a blank line, it names the issue. Before the user has tested it: `Refs #N`. The commit after "tested": `Fixes #N`, for a step `Fixes #<the step's sub-issue>`; the last step's commit also has `Fixes #N` for the whole issue. Never "Fixes" for something not tested: GitHub closes the issue at the push.

## Phase 1: docs and commit message
Only when the user has tested the whole step; if part of the test failed, fix that first.
- Run the checks in CLAUDE.md "Build specifics"; all must pass.
- Check that nothing under `original/` changed: the files and their SHA-256 match "Original file" in NOTES.md (`sha256sum original/*`; `original/` is gitignored, so git status can't show it).
- Check the changed files for anything on the "Never in tracked files" list in CLAUDE.md.
- Log the step in NOTES.md: patches, test results, and the "Patched files" list for any new file in `patched/`.
- Check that this step's findings, dead ends and decisions are written down: docs/research/ (one file per topic, updated in place) and docs/decisions.md.
- A Progress comment on the issue, or on the step's sub-issue (`tracker.py comment`), ~10 lines at most, starting "Progress (YYYY-MM-DD): " or "Progress, step X (YYYY-MM-DD): ": what was built, choices, test results, what the next step does. If this changes the plan of a later step, edit that step's sub-issue.
- Finished issue: update "Done:" in CLAUDE.md Status if there is a new build or release.
- Update the other docs the change affects (CLAUDE.md "Build specifics": Docs to update).
- If CHANGELOG.md exists and users can see the change, add one plain-language line under Unreleased (not for refactors or tests).
- If the step added anything made by someone else (a tool, library, asset, or copied or adapted code), add it to README.md "Credits" with its author, license and link.
- Give the commit message as plain text in a code block.
- Say what comes next: the next step, or the first Todo card (`tracker.py list --status Todo`; empty: say so), and the command to start it in a new chat, in its own code block: `/build-issue N`, or `/build-issue N, step B` for the next step of a bigger issue.

## Phase 2: commit (when the user says "commit", or "tested" in a worktree)
Other Claude sessions may be editing this folder at the same time.
1. Run git status. Show the files this session changed; list any other changed files as "left untouched (another session)".
2. Stage only this session's files, by explicit path. Never git add -A, git add . or git stash.
3. Commit with the message from phase 1. No Co-Authored-By or other attribution lines.
4. Never push; the user pushes.
5. After the commit that follows "tested": move the card, or the step's sub-issue, to Tested (`tracker.py move`). With the last step, the parent issue too. A step with another one after it: the next step's sub-issue goes from Backlog to In progress on the same branch. Never close an issue: the user's push does that.
