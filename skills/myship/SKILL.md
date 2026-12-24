---
name: myship
description: Ship the current work in one step, commit, push, release and reinstall the local copy, or up to a given level, following each repo's own documented mechanism. Runs when the user invokes /myship, or is read and followed when the user says "encárgate" about work in their own repos.
argument-hint: "[commit|push|release|install|deploy]"
disable-model-invocation: true
---

# /myship [commit|push|release|install|deploy]

The user invoked this command explicitly, or said "encárgate" (any form:
"encárgate de todo", "hasta el final", "shippea") about work in their own
repos, which grants level `install` (see the global CLAUDE.md, "Encárgate en
mis repos"). In that second case the model reads this file and follows it
without asking. The level is the authorization for that level **and the ones
below it, nothing more**. With no
argument the level is `install`: the whole cycle except `deploy`, which touches
production and is always explicit.

```
commit  <  push  <  release  <  install  <  deploy
```

Stop at the first failure and report it; never skip a failed step to reach a
higher level. A failure stops its own repo; the others go on.

## Scope: finish, do not ask again

- **Every own repo the work touched**, not only the cwd's: list them first
  (the ones this session committed to or edited, plus the repos of its task)
  and run the levels in each. "The push of the other repos is pending" is
  never a valid ending.
- **The invocation answers the open question.** When the last message asked
  whether to push, merge or release something, `/myship` is the yes to all of
  it, with what that message said about it. Never ask for it a second time.
- **Earlier unpushed commits on `main`** go out with the push. Read their
  subjects and diff first, run the repo's checks, and say in the report what
  they were and what they turn on (a workflow, a scheduled job). Being from
  another day or session, or touching a CI workflow, is not a reason to stop.
- **`main` behind or diverged from its remote** is routine: `git fetch`, then
  `git merge origin/main` (a fast-forward when there is nothing local),
  checks again, push. Never a rebase of commits already merged, never a force
  push.

What does stop a repo, and only that repo:

- a secret, or private data in a public repo, in what would be pushed;
- failing checks, or a merge conflict whose resolution is not obvious;
- a push that itself deploys, migrates a schema or changes production data
  (`deploy` was not asked for);
- commits marked as unfinished (`wip`, `fixup!`).

Ship every other repo first, then put what stopped in **one** question at the
end, with the reason and the command ready.

A level the repo does not document (no release recipe, no install step) is
not a failure when the user did not name it: say "no documented <level>,
stopped at <previous level>" and report what was done. It is a failure when
the user wrote that level.

## commit

Follow the `gen-commit-msg` skill entirely: staging rules (this session's files
only, never `git add -A`), owner check, hooks (never `--no-verify` on your own),
message format. "Everything" in the user's words means everything from this
session. Uncommitted changes of another session stay unstaged and are
mentioned; they do not block the push of what is committed.

Nothing to commit is not an error: say so and continue to the next level if one
was requested.

## push

Resolve the owner (`gh repo view --json owner -q .owner.login`; see "The gh
account" below if that returns 404 on a repo of the user's) and whether the
repo declares a PR workflow: branch protection on `main`, a `CONTRIBUTING`
that asks for PRs, a hook that rejects pushes to `main`, or a command of its
own that ends in a PR (able's `/commit-push-pr`).

- **Own repo (`asumaran`) without a PR workflow, on `main`:** `git push`,
  earlier unpushed commits included (see "Scope").
- **Own repo without a PR workflow, on a branch or worktree:** this invocation
  **is** the request to integrate. Follow the `worktree` skill, "Integrating
  the work back into main" (`wt merge` from the main checkout on `main`,
  checks green first), then push `main`. Do not remove the worktree unless the
  user asked.
- **Any repo with a PR workflow, and every repo of another owner:** push the
  branch, never `main`. Then open the PR, ready for review (not a draft): with
  the repo's own command when it has one (`/commit-push-pr`, which also
  handles able's changesets), else `gh pr create` with a title and body in
  the repo's format (its template when there is one). A PR that already
  exists for the branch is updated by the push alone. **Stop here**, whatever
  level was asked: report the URL and say that the merge, any release PR the
  repo generates and what follows are the user's. `/myship` never merges a PR.

A branch that already has an upstream: plain `git push`. The first push is
explicit, because a bare `git push -u` fails without an upstream under the
default `push.default=simple`:

```bash
branch=$(git symbolic-ref --short HEAD)
remote=$(git config "branch.$branch.pushRemote" || git config remote.pushDefault || git config "branch.$branch.remote" || echo origin)
git push -u "$remote" "HEAD:refs/heads/$branch"
```

## release

Use only the mechanism the repo documents. Look, in order:

1. The repo's `CLAUDE.md`: a `## Releasing` or `Release & deploy` section.
2. `scripts/release.sh` (read its header for usage).

If neither exists, stop and say the repo has no documented release; do not
improvise tags or versions.

Before running, show the user what will happen (version, tag, what gets
published). Versions:

- If the script derives the version itself (e.g. `asdev`), run its
  `--dry-run` first when it has one and show the result.
- If the script needs the version as an argument (the herdr `as*` plugin
  family: `scripts/release.sh X.Y.Z`), derive it from the Conventional Commits
  since the last `v*` tag: a breaking change (`!` or `BREAKING CHANGE`) bumps
  major, any `feat` bumps minor, anything else bumps patch. State the derivation.
- If the repo documents a manual tag (e.g. asreviewer), follow its exact format.

Never treat a `--no-push` flag as a dry run unless the script says so: some
create the commit and tag locally anyway.

### The gh account

`gh` is logged into more than one account (`gh auth status`): the work one is
usually the active one and has no write access to the user's own repos. Before
anything that calls `gh` (the release script included, it runs `gh release
create`), compare the repo owner with the active account. When the owner has a
login of its own that is not active, run the script and every later `gh` call
with that account's token in the command's environment:

```bash
GH_TOKEN="$(gh auth token --user <owner>)" scripts/release.sh X.Y.Z
```

Never `gh auth switch`: it changes the user's global state. A 404 from `gh` on
a repo of the user's is the wrong account, not a missing repo.

### Recovering a half-done release

A release script that fails after it pushed and tagged (the GitHub release
step with the wrong account, a network error) is not run again: the tag and
the commit are already out. Finish the step that failed by hand, the way the
script would have (for the `as*` family: regenerate the notes from the commit
subjects since the previous tag, then `gh release create <tag> --verify-tag
--title <tag> --notes-file <notes>`), and report what was completed by hand.

## install

Leave the copy the user runs every day on the code just released. The repo's
recipe first: `## Releasing`, `## Build & run` or `## Install` in its
`CLAUDE.md` or README. When it says nothing and the repo is a herdr plugin
(`herdr-plugin.toml` at the root), `herdr plugin list` says how it is
installed:

- `local:<path>` (linked to this checkout): the plugin runs the binary the
  manifest names from the repo root, and symlinks such as `~/.local/bin/<bin>`
  point at the same file, so a release never updates it. Rebuild it:
  `go build -o <bin> .` (or the build the repo documents). Confirm with
  `./<bin> -version` or an equivalent read-only run.
- Installed from GitHub: wait for the release workflow to attach the binaries
  (`gh run list --workflow release.yml --limit 1`, then `gh run watch <id>
  --exit-status`, with the owner's token as above), then
  `herdr plugin update <id>`.

No recipe and no manifest: say so and stop.

## deploy

Only if the repo documents a deploy, and only following its gate exactly (e.g.
asreviewer: wait for the tag's CI with `--exit-status`, then pass that tag
explicitly to the deploy script). No documented deploy: stop and say so.

## Report

Per repo, one line per level reached: commit hash and subject, what was pushed where (or
the PR's URL and that the rest is the user's), version and tag released,
what was reinstalled (`rebuilt ./asgitlog, linked plugin`, `herdr plugin
update ...`), what was deployed. Say when a `gh` call ran with another
account's token and when a step was finished by hand. If a level was not
reached, say which and why.
