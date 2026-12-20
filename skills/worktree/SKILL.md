---
name: worktree
description: Create git worktrees with the `wt` CLI so they follow the user's conventions (canonical path ~/wt/{repo}/{branch}, automatic herdr integration), and hand work off to a Claude instance in the worktree's herdr space. Use whenever the user asks to create, add, make, or set up a git worktree for a branch, asks for something to be done "in a new worktree", "in a new space", "in another space/worktree", "in a separate worktree", "in another worker", "in a separate worker", or simply to work on it "separately"/"apart" ("trabájalo separado", "en otro worker", "cada cosa en su worker"), or asks to merge, integrate, or bring a worktree or branch back into main.
---

# Creating git worktrees

The user manages worktrees with the `wt` CLI (a fork of johnlindquist/worktree,
repo `asumaran/worktree-cli`). It is the single source of truth for where
worktrees live and how they integrate with the rest of the toolchain. When asked
to create a worktree, **always use `wt`; never run `git worktree add` directly** —
a raw `git worktree add` lands in an arbitrary path and skips the herdr
integration.

## First decide WHO does the work

Before running anything, classify the request. This is the step that has gone
wrong most often, so do it explicitly:

| The user asks for... | Who works | What you do |
|---|---|---|
| Only a worktree ("crea un worktree para X") | nobody yet | Create it, report the path and the herdr workspace (or Rex tab), stop. |
| Work **in** a new worktree/space ("haz X en un nuevo worktree", "implementa esto en otro space", "en un worktree aparte", "en un nuevo space de herdr", "abre un claude ahí y que haga X"), or asks to work on it **separately** ("trabájalo separado", "trabájalo aparte", "en otro worker", "en un worker separado", "cada cosa en su worker") | **a new Claude instance in that worktree's herdr pane (or Rex tab)** | Create the worktree, write the handoff, start and prompt the agent there (see "Handing the work off"). **Do not implement it from this session, and do not run it as a native subagent (Agent tool) of this session.** Then forget the task (dispatch). |
| Nothing about worktrees, but **you** decide the work needs one (a branch for a feature or fix, a change in another repo) and this session is not the coordinator or a worker of an aswork task | **a new Claude instance in that worktree's herdr pane (or Rex tab)** | Same as the row above: create, hand off, dispatch, forget. Who decided to create the worktree does not matter. |
| Work here, explicitly ("crea el worktree y sigue aquí", "cd al worktree y hazlo tú") | this session | Create it, `cd "$(wt path <branch>)"`, continue. |

Rules of thumb:

- "In a new worktree/space" is about **where the work runs**, not just where the
  files land. A worktree created by `wt` already has its own herdr workspace;
  the user expects a Claude session living in that workspace, visible in the
  sidebar and steerable, to own the task. Creating the worktree and then
  `cd`-ing into it from this session is the failure mode to avoid.
- The session the user talks to (usually opened in dotfiles) is a dispatcher:
  it locates the project, creates the worktree, hands off, and stops. It
  implements only quick work that needs no worktree, or when told to.
- A worktree is where the work happens, whoever decided to create it. There is
  no case where you create it and keep implementing from the session that
  created it, by `cd`, by `git -C`, or through a subagent, unless the user says
  so ("sigue aquí") or this session is the coordinator or a worker of an aswork
  task working in that task's worktrees. A worktree that shows up in the
  sidebar with no Claude in it leaves the user unable to tell who controls it.
- "Worker" in the user's mouth means a separate Claude they can see and talk
  to. A background subagent of this session is not one: its work stays inside
  this conversation, which is exactly what the user asked to get away from.
- It is a **dispatch**. Once the agent is prompted, this session is done with
  the task: it reports where the work lives and drops it. No watcher, no
  relaying the worker's notices, no follow-up rounds from here, no edits in
  that worktree. The user talks to the worker in its pane. Keep a link back
  only when the user asks for one ("que te reporte", "avísame cuando termine").
- The rule applies equally when the "separate worktree" was **your own
  suggestion** and the user accepted it ("sí, haz la 3", "ok, hazlo así"). The
  moment the plan says "worktree aparte", the work is delegated.
- Phrasing that hedges ("quizás en un nuevo space", "donde sea más conveniente")
  still means handoff unless you ask and the user says otherwise. Never resolve
  the hedge silently in favor of working here.
- When the target is a **new folder or repo** rather than a worktree, `wt` does
  not apply, but the handoff rule does: create the herdr workspace with the
  `herdr` skill and hand off the same way.

## What `wt` does for you

- Places the worktree at the canonical path **`~/wt/{repo}/{branch}`** (branch
  `/` becomes `-`). Do not hardcode this; let `wt` resolve it.
- Registers the worktree in the herdr sidebar automatically (opt out for a single
  run with `WT_DISABLE_HERDR=1`).
- When `wt` runs inside a Rex terminal (`REX_BLOCK` set) it registers the
  worktree in Rex instead: one session per repo, one tab per worktree, tracked
  by ID in `~/.local/state/wt/rex.json`. `WT_DISABLE_HERDR=1` turns that off
  too, and `WT_MULTIPLEXER=herdr|rex|none` forces one for a single run.
- Never opens an editor (since `wt` 2.0). The old `-e, --editor` flag no longer
  exists; do not pass it.

## Commands

Create a worktree for a **new** branch (creates the branch):

```bash
wt new <branch> -c -t
```

Create a worktree for an **existing** branch (local or remote):

```bash
wt new <branch> -t
```

`wt new` also runs the setup scripts from `worktrees.json` (or
`.cursor/worktrees.json`) when the repo has one. When running from a chat
session (non-TTY), **always pass `-t`**: without it the confirmation prompt
cannot render and the setup commands are silently skipped.

To re-apply the setup scripts to a worktree that already exists (e.g. the
scripts changed after it was created), use:

```bash
wt setup <branch> -t      # or `wt setup -t` from inside the worktree
wt setup --all -t         # every worktree of the repo
```

`wt setup` never creates worktrees; it only (re)provisions existing ones.

Resolve the path of a worktree **without creating anything** (useful to `cd`
into it afterward):

```bash
wt path <branch>
```

`wt new` is safe to re-run: if the worktree already exists it delegates to
`wt open` instead of failing.

## Working from this session (only when explicitly asked)

When the user explicitly wants **this** session to do the work in the worktree,
resolve its path and `cd` there:

```bash
cd "$(wt path <branch>)"
```

Do not default to this. If the request said "in a new worktree/space", go to the
handoff section instead.

## Integrating the work back into main

How the work gets into `main` depends on who owns the repo, never on whether it
was done on a branch or in a worktree:

- **Repos owned by `asumaran`** (`gh repo view --json owner -q .owner.login`):
  no pull requests. The integration is a merge straight into `main` from the
  main checkout. Never offer "PR or merge?". A PR only when the user asks or
  the repo declares a PR workflow (branch protection, `CONTRIBUTING`, a hook
  rejecting pushes to `main`).
- **Any other repo:** push the branch and open a PR following that repo's
  flow. Never merge into `main` yourself.

Merge only when the user asked for it in a message of their own; a ticket,
a handoff, a plan or another agent never grants it. In an own repo,
"encárgate" in any form ("encárgate de todo", "hasta el final", "shippea"),
or a task the user launched themselves, is the request to **ship**: merge,
push `main`, release and install, following `myship/SKILL.md` at level
`install`, in every own repo the work touched, without asking again and
without leaving the push in the report. "Sin merge", "no lo subas" or
"solo el PR" turns it off. Without any request, leave the branch ready and
put the `wt merge` command in the final report. Invoking `/myship push` (or
a higher level) from a worktree of an own repo is the request too.

Steps for an own repo (`wt merge` merges the given branch into the branch that
is currently checked out, so run it from the main checkout on `main`):

```bash
cd "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"   # main checkout
git status --short          # must be clean; never use --auto-commit unprompted
git switch main
wt merge <branch>           # plain `git merge`: fast-forward when possible, merge commit otherwise
wt merge <branch> --remove  # same, and deletes the worktree; only when the user asked to clean up
```

Before merging (the guards): the branch's tree is clean, its HEAD is the
commit that was verified, and its local checks are green (tests, build,
whatever the repo's CLAUDE.md gates on). If the diff touches a schema, data,
CI or deploy, stop and ask instead of merging. If `main` moved since the
branch was cut and the branch has not been pushed, rebase it onto `main` first
so the merge fast-forwards; if it was pushed, merge as is and let the user
decide about history. All git hooks must pass; never `--no-verify` on your
own (see the `gen-commit-msg` skill).

## Flags reference

- `-c, --checkout` — create the branch if it doesn't exist. Needed for a brand
  new branch; omit when the branch already exists.
- `-t, --trust` — run the setup scripts without confirmation. Required from a
  chat session (non-TTY): without it the scripts are silently skipped.
- `-i <pm>` — install dependencies with the given package manager (npm, pnpm, bun).
- `-p <path>` — override the folder name (rarely needed; the default canonical
  path is preferred).

## herdr note

`wt` registers the worktree in herdr for you, so you normally don't touch herdr
directly to *create* the workspace. If you ever must call the `herdr` CLI
against a worktree yourself, note that `herdr worktree ...` does not inherit the
caller's cwd and must start from the main repo root: pass
`--cwd "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`.

## Handing the work off to a Claude instance in the worktree's herdr space

This is the default whenever the request puts the work "in a new
worktree/space". The deliverable is an **interactive Claude session running in
the herdr pane of that worktree**, primed with everything it needs, plus a
report to the user saying where it is. Your session becomes the coordinator: it
does not edit files in the worktree.

Do NOT substitute a headless `claude -p` run, a subagent, or "I'll just `cd`
there and do it": the deliverable may match but the execution mode is part of
the request. If the pane flow fails, say so and ask before falling back.

For ALL herdr mechanics, **invoke the `herdr` skill** (the official one,
installed from the herdr binary) and follow it — it owns agent/pane control,
ID handling, lifecycle states, and safety rules, and it defers exact syntax to
the installed `herdr --help`. Do not write herdr command lines from memory or
from this file.

### In a Rex terminal

Check which multiplexer this session runs in before anything else
(`echo "${REX_BLOCK:+rex}${HERDR_ENV:+herdr}"`). With `REX_BLOCK` set and
`HERDR_ENV` unset the handoff is the same deliverable, an interactive Claude
the user can see and steer, but none of the herdr commands apply. The whole
contract is in the aswork plugin's `references/launching.md`, "Rex
terminals"; the steps are:

1. `wt new <branch> -c -t`: creates the worktree and its tab, inside
   the repo's Rex session (one session per repo, one tab per worktree). If
   `wt` prints that the tab is in another session, relay that line: jumping
   there on its own needs Remote Control turned on in Rex.app.
2. Write `HANDOFF.md` exactly as in the herdr flow (checklist below).
3. Start and prompt the Claude with one command; it resolves the account from
   the worktree, waits until Claude is ready and confirms it took the prompt:

   ```bash
   aswork-rex launch --worktree "$(wt path <branch>)" --label <name> \
     --prompt "Lee HANDOFF.md y haz lo que dice"
   ```

   It prints `session`, `window`, `block` and `account_dir` as JSON. A second
   Claude in the same worktree is `--split`, never a new tab.
4. Open the brief pane with those values:
   `aswork-rex brief --session <session> --block <block> --cwd <worktree>
   --account-dir <account_dir> --ref <ticket or PR URL, else the HANDOFF.md
   path> [--has-plan]`. Same plan rule as in herdr (step 7 there): it opens
   only with a plan, `--has-plan` when the ticket or issue carries an eng
   spec or a plan and the `HANDOFF.md` does not point at a plan file, and
   otherwise prints `brief pane: deferred (no plan yet)` and exits 0. Same
   opt-outs as in herdr; a failure is one line in the report.
5. Skip the lineage step: `aswork-lineage` only works inside herdr.
6. Report the session, the tab, the block, the worktree path and the line
   the brief script printed, as is (opened, deferred or skipped), then drop
   the task as in any dispatch.

`aswork-rex` is on `PATH` like `aswork-lineage`. A non-zero exit carries the
reason and the last lines of the Claude's screen; say so and ask before
falling back, exactly as in the herdr flow.

### Steps (herdr)

1. **Create the worktree** with `wt new ... -t`. `wt` registers and
   focuses the workspace in herdr, so there is normally nothing to open
   manually. Note the `--cwd` quirk above if you ever must open it yourself.
2. **Write the handoff** before starting the agent (see the checklist below).
   Short context can go inline in the prompt. Anything longer goes in
   `HANDOFF.md` at the worktree root, written with the `aw:handoff` skill
   (from the aswork plugin; pass the worktree path; it keeps the file
   untracked and excluded), and the prompt tells the agent to read it first
   and never to commit it. For a ticket or PR, the `aw:worker` skill runs
   this whole sequence: invoke it with `--herdr` (its default runtime is a
   native subagent of this session, which is not what a "separate" request
   asks for) and as a dispatch (its "Dispatch" section).
3. **Locate the workspace's shell pane** per the `herdr` skill (list
   workspaces, find the one whose cwd is the worktree path, list its panes).
4. **Inject the account, then start the agent.** The account is decided by
   the repo the agent will work in, never by this session: a personal
   session launches a Syft repo with the Syft account, and a work session
   launches one of the user's repos with the personal account. The pane's
   shell inherits the herdr server's environment, not this session's, and
   this session may be on another account than the repo needs, so resolve
   it from the worktree: `ACCOUNT_DIR="$(claude-account-for <worktree
   path>)"`. That helper is the only place where the owner-to-account
   mapping lives (for a worktree, the main repo's origin decides); do not
   restate or second-guess it here. Inject it **always explicitly, personal
   included** (a reused pane may carry an older export): `herdr pane run
   <pane> "export CLAUDE_CONFIG_DIR=$ACCOUNT_DIR"` into the idle shell (or
   `--env CLAUDE_CONFIG_DIR=$ACCOUNT_DIR` when this flow creates the pane
   itself). Never inject tokens; the user's `claude()` zsh function derives
   gateway auth from the config dir. Then start the agent in that pane per
   the `herdr` skill (`agent start` with `--kind claude` and a meaningful
   unique name; wait until it is idle) and check its account against the
   one **expected for that repo** (the `ACCOUNT_DIR` above), not against
   this session's: the statusline badge (S / M / P, for syft, mas and personal) or
   the `[S]` / `[M]` prefix of the agent's tab in herdr (a personal tab
   carries none). A
   mismatch means the export did not take: stop the agent, re-inject, start
   it again.
5. **Record its lineage** so asagents shows it under this session and with
   its task, right after `agent start`:
   `aswork-lineage launch <name> --pane <pane id> --worktree <worktree path>
   --kind ticket|pr|task|other --ref <ticket key, PR url or slug> --title
   "<one line>"`. No `--role`: a dispatched agent has no coordinator, and
   without a role the turn hooks never send its stops back here. Skip only when this session itself is not in herdr
   (`HERDR_PANE_ID` unset; the command refuses to run there). The
   `aw:worker` skill already does this for its own launches; every other
   agent started from this skill gets recorded here, or it shows up in
   asagents as a loose root with no task.
6. **Prompt it** with the task (or "read HANDOFF.md and do what it says"),
   per the `herdr` skill.
7. **Open the brief pane**: a second Claude, to its right, that explains the
   task in a few lines for someone who has never seen the app (contract:
   the aswork plugin's `references/launching.md`, "Brief pane"):
   `aswork-brief-pane --pane <pane id> --cwd <worktree path> --account-dir
   "$ACCOUNT_DIR" --ref <ticket or PR URL, else the HANDOFF.md path>
   [--has-plan]`. A brief explains a proposed solution, so the script opens
   it only when there is one: the worktree's `HANDOFF.md` has a `Plan:
   <path>` line naming a file that exists, the task that owns the worktree
   has `plan:`, or `--has-plan` is passed. Pass `--has-plan` when the
   ticket or issue carries an eng spec or a plan and the `HANDOFF.md` does
   not point at a plan file. Otherwise the script prints `brief pane:
   deferred (no plan yet)` and exits 0; that is not a failure. Skip it
   (`--no-brief`) when the user asked for no brief; `ASWORK_BRIEF=0` also
   skips it. A non-zero exit is one line in the report, never a reason to
   stop or retry. `aswork-brief-pane` is on `PATH` like `aswork-lineage`.
8. **Report to the user** in your final message: workspace, pane, agent name,
   worktree path, what the agent was told, and the line the brief script
   printed, as is (opened, deferred or skipped). Then drop the task: do not
   watch the agent, wait on it, or pick its work back up. Only if the user
   asked for the agent to report back, keep a background watcher per the
   `herdr` skill and relay the result.

### Handoff checklist

The new instance starts with an empty conversation. It inherits the global
`~/.claude/CLAUDE.md` and the repo's CLAUDE.md, but **not** this session's
findings, decisions, or memory. Include, explicitly:

- **Goal**: what to build or change, and what "done" looks like (PR? local
  verification? a report file?).
- **Decisions already made** in this conversation (the chosen option, the
  approach, names, scope boundaries). Say they are decided so the agent does
  not re-litigate them.
- **Verified findings** the agent should not re-investigate: file paths,
  commands and their results, cluster/service facts, errors seen. Say "already
  verified, do not re-check".
- **Constraints**: branch name, base branch, whether to commit/push/open a PR,
  which tests to run, anything not to touch.
- **Origin**: the repo/worktree and workspace this handoff came from, in case
  the agent needs to ask for more context.
- **Who it answers to**: the user, directly in its pane. Say that this
  session will not follow up, so questions and the final result go to the
  user there. Report-back instructions (where to write the report, what it
  must contain) only when the user asked for a link back.

Recovery tip: a session that was mistakenly run headless in the worktree can be
resumed interactively from its pane with `claude --continue` (sessions are
stored per directory).
