---
name: wdion-pr
description: Create a wdion_-prefixed branch for the current changes, write the commit and PR description, push to GitHub, and open a pull request against main.
user_invocable: true
---

# wdion-pr — Branch, Push, and PR with the `wdion_` prefix

Every branch created by this skill MUST be named `wdion_<short-kebab-description>`
(e.g. `wdion_devcontainer-names-and-cleanup`, `wdion_fix-dind-host-dockerd-kill`).

## Steps

1. Inspect the changes:
   - `git status` and `git diff` (staged and unstaged)
   - `git log --oneline -5` to match the repo's commit message style
   - `git branch --show-current` to see where you are
2. Pick the branch:
   - If already on a `wdion_*` branch, reuse it — do not create a new one.
   - Otherwise derive a name from the diff: `wdion_` + 2–6 lowercase kebab-case words
     describing the change. Only ask the user if the changes cover unrelated topics
     (then ask which to include, or whether to split into multiple PRs).
   - Check it doesn't already exist: `git branch -a --list '*<name>*'`.
   - `git checkout -b wdion_<name>` (uncommitted changes carry over).
3. Stage only the relevant files by name — never `git add -A`. Never stage `.env`,
   `.env_GH`, credentials, tokens, or anything under `labs/` (nested customer repos).
   Leave unrelated modified files (e.g. stray `.gitmodules` edits) unstaged and mention them.
4. If the changes touch `containers/base/`, `common/`, or the build Makefiles, run
   `.claude/skills/run-smoke/smoke.sh prod` first. If it fails, stop and report.
5. Commit with a concise imperative subject (≤ 72 chars) and a short body explaining
   *why*. Use a HEREDOC so formatting survives. End with the commit attribution
   lines from the session's attribution guidance, if any.
6. Push: `git push -u origin wdion_<name>`
7. Write the PR description and open the PR against `main`:
   ```bash
   gh pr create --base main --head wdion_<name> --title "<short title>" --body "$(cat <<'EOF'
   ## Summary
   - <what changed and why, 1–4 bullets>

   ## Changes
   - `<file>` — <what changed in it>

   ## Test Plan
   - [ ] <how it was / should be verified>
   EOF
   )"
   ```
   Add the PR attribution line from the session's attribution guidance, if any, at the end of the body.
   If a PR already exists for the branch (`gh pr view` succeeds), push only and report the existing URL.
8. Return the branch name and PR URL to the user.
