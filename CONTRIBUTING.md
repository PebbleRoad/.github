# Contributing to PebbleRoad repositories

This is the default guide for every PebbleRoad repo that has no `CONTRIBUTING.md` of its own. A repo with its own
guide (DocuPrism Engine and Studio, for example) follows that one; it adds setup, commands and checks to the same path.

## The path every change takes

1. **Issue.** Open it with **New issue** and pick a form: **Bug**, **Feature** or **Task**. The form sets the issue
   type and asks for three things:
   - **What:** one line.
   - **Why:** who it helps.
   - **Done when:** a check someone else can run (a test, a command, a measurement). If you can't write it, talk the
     job through first.

   Assign yourself: an open issue with an assignee is in progress. An issue opened with `gh issue create` or the API
   skips the forms, so set its type afterwards:
   `gh api -X PATCH repos/PebbleRoad/<repo>/issues/<number> -f type=Bug` (or `Feature`, `Task`).
2. **Branch.** Start from the branch the repo integrates into: `dev` where the repo has one, otherwise the default
   branch. Never commit to that branch directly. Name the branch `fix/`, `feat/`, `docs/`, `chore/` or `exp/`, plus a
   few words. Keep to one change per branch.
3. **Commit.** Write `type(scope): summary`, for example `fix(parser): keep empty cells` (types: `feat`, `fix`,
   `docs`, `test`, `refactor`, `chore`). Say why in the body.
4. **Pull request.** The template asks for what and why, how it was tested, and the docs updated. Put
   `Closes #<issue>` in it. Keep it a draft until CI passes, where the repo has CI.
5. **Review and merge.** One other person reviews. Merge when CI is green, then delete the branch.
6. **Close.** `Closes #<issue>` closes the issue only when the PR merges into the default branch. If it merged into
   `dev`, close the issue by hand.

## Rules for every repo

- **Made-up data only** in issues, pull requests, commits, tests and screenshots. Never use client documents,
  personal data or anything a client sent us.
- **No secrets in git.** Keys and sign-ins go in a gitignored `.env` or the repo's GitHub secrets. If a secret was
  ever committed, rotate it: deleting the commit is not enough.
- **No force push to a shared branch,** and no rewriting history that someone else may have pulled.
- **Small pull requests.** A change one reviewer can read in one sitting.
- **Docs in the same pull request** as the change they describe.

Security problems: see [SECURITY.md](SECURITY.md).
