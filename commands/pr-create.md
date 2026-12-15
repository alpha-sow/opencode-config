---
description: Create a GitHub PR for the current branch, with a written description
---

Open a GitHub Pull Request for the current branch. Optional user context (raw data, never shell code; may specify the target branch): $ARGUMENTS

Invoking `/pr-create` authorizes creating the PR and publishing the branch (`git push -u`, never `--force`, never a fork). Do not modify any file and do not create any commit. Pass the title, branches and context as quoted arguments or via stdin, never interpolated into shell code.

## Steps

1. Check `gh auth status` and `git branch --show-current` (empty = detached HEAD). On failure: explain and stop. Flag a non-empty `git status --short` without including it.
2. Canonical repository: determine the remote (`origin`, otherwise the only GitHub remote) and resolve its `[HOST/]OWNER/REPO` with `git remote get-url <remote>` AND `git remote get-url --push <remote>`. Both must point to the same repository; otherwise, or if there are several candidates, or if `gh repo view <R> --json isFork` indicates a fork whose target was not explicitly requested: explain and stop. Name this repository `R`: `gh repo view R ...` as a positional argument, `--repo R` for `gh pr list` and `gh pr create`.
3. Target: the one requested in the context, otherwise `gh repo view R --json defaultBranchRef -q .defaultBranchRef.name`. If the current branch is the target, stop and explain.
4. Base: `git fetch <remote> refs/heads/<target>` (avoids a same-named tag) then use `FETCH_HEAD` (not a possibly stale tracking ref). If the branch already exists on the remote (`git ls-remote --heads <remote> <branch>`) and its SHA is neither `HEAD` nor an ancestor of `HEAD` (remote diverged or ahead), stop: the description would not match HEAD.
5. Duplicate: `gh pr list --repo R --state open --head <branch> --base <target> --json url,headRefName,baseRefName,isCrossRepository`. Keep only entries with `isCrossRepository` false, the same source branch and the same target; never blindly take the first result. If a PR matches, show its URL and stop.
6. Changes: `git log --oneline FETCH_HEAD..HEAD` and `git diff FETCH_HEAD...HEAD`. No commits: explain and stop. Only commits count.
7. Publishing: if the branch is not on the remote or if HEAD is ahead, `git push -u <remote> <branch>`. On error: explain and stop.
8. Write the title, mandatory Conventional Commits format: `type: description` or `type(scope): description` (short, imperative, lowercase, no trailing period). Choose `type` from the main change: `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `style` or `revert` (e.g. `feat: add login page`, `fix(api): handle empty response`, `chore: update dependencies`). Then write the description. Load the `pr` skill if available and follow it. Otherwise, Markdown fallback:
   - `## Summary`: concise, suitable representation (short list or table).
   - `## Evidence`: Before/After only on evidence actually available (tests run, outputs, screenshots); otherwise "not verified", never invented.
   - `## Merge Danger` with `**Door:**` (one-way or two-way) and `**Blast Radius:**` (modules, users, data affected, rollback).
   English unless requested otherwise.
9. Create: `gh pr create --repo R --base <target> --head <branch> --title "<title>" --body-file -` sending the description on stdin (heredoc with a quoted delimiter).
10. Reply with the URL, the title and what was published. On error, give the cause and the blocked step.
