# PebbleRoad/.github

Organisation-wide defaults. `PULL_REQUEST_TEMPLATE.md` is the pull request template for every PebbleRoad repo
that has no template of its own. A repo that needs a different one adds `.github/PULL_REQUEST_TEMPLATE.md`.
`ISSUE_TEMPLATE/` holds the three issue forms, **Bug**, **Feature** and **Task**. Each sets the organisation's
issue type of the same name and asks for What, Why and Done when; `config.yml` turns blank issues off, so every
issue opened on github.com picks one. A repo that adds its own `.github/ISSUE_TEMPLATE/` replaces all of them.
Issues opened with `gh` or the API skip the forms: set the type with
`gh api -X PATCH repos/PebbleRoad/<repo>/issues/<number> -f type=Feature`.
`CONTRIBUTING.md` is the contributing guide for every repo without its own: issue, branch, commit, pull
request, review, close, and the rules every repo keeps.
`SECURITY.md` is the security policy for every repo without its own. `profile/README.md` is the organisation's
public profile page on github.com/PebbleRoad.

This repo is public because GitHub only applies defaults from a public `.github` repo. Keep code and secrets out.
