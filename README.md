# diatom

> **Archived.** Threads in [paseo](https://github.com/dmikalova/paseo) replace
> diatom. Nobody maintains this repository.

A harness that runs coding agents continuously through a priority queue of work
while a human reviews their commits asynchronously and streams corrections back
in. The design is in [`docs/adr/`](docs/adr/) and the vocabulary in
[`CONTEXT.md`](CONTEXT.md).

## Status

The scheduler core runs:

- the Markdown queue (ADR 0002)
- integration and workstream branches (ADR 0003)
- priority order and batching (ADR 0004)
- the gate and git hooks (ADR 0005)
- the Claude Code runner (ADR 0006)
- one window per repo, with its scheduler inside (ADR 0007)
- questions that park tasks (ADR 0009)
- sessions with only explicit context (ADR 0011)
- the reviewer, with revisions landing as fixups (ADRs 0001 and 0008)
- triage of intake, and grilling with plan sign-off (ADRs 0009 and 0010)
- landing done goals as a stack of pull requests (ADR 0003)
- a pull request per goal, with its checks read back to the agent (ADR 0014)
- suspending and resuming sessions, and updating itself (ADR 0012)

## Install

```bash
go install github.com/dmikalova/diatom/cmd/diatom@latest
```

Installed this way, diatom can keep itself on the latest release: set
`autoUpdate = true` in `~/.config/diatom/config.toml`. A diatom built from a
checkout never updates itself.

To run your own changes, build the checkout and put that binary first on your
`PATH`:

```bash
go build -o ~/.local/bin/diatom ./cmd/diatom      # from the checkout
```

`go run ./cmd/diatom` works for a one-off command, but not for the window: the
scheduler puts its own executable on each agent's `PATH` as the task tool, and
`go run` deletes the binary when it exits.

diatom keeps nothing in a repo. Its state lives in `~/.local/share/diatom`,
under a directory named after the repo's origin, so no repo has to ignore it.
A repo with no origin cannot be worked on, because diatom has no name for its
state.

## Use

[`docs/walkthrough-vex.md`](docs/walkthrough-vex.md) walks through a whole run
on vex, from goals to landing them.

diatom works in the repo it is started in, from anywhere inside it. For two
repos, run two diatoms.

```bash
cd ~/Code/github.com/dmikalova/vex
diatom
```

That opens diatom's window, which runs the repo's scheduler too. Quitting with
`q` or ctrl+c, or closing the terminal, suspends the running sessions, and they
carry on the next time diatom opens: nothing runs while it is closed. A second
diatom on the same repo only views, and answering and reviewing still work
there.

The nav down the left lists Next, the intake and the repo's goals, then a
menu with the finished goals, the scheduler's log and the spending, and the
intake box at its foot. The main pane shows what the nav selects. The footer
shows what sessions cost today, over the last 7 days and over the last 30, as
`D$22 · W$80 · M$200`, red where it spends the repo's budget. Clicking it opens
the spending: what each of the last 30 days cost, each day opening to what
each goal and session spent on it.

- **Next** is what waits on you, across every goal, one item at a time: goals
  ready to finish with the hunks finishing them brought, then plans to sign
  off, then questions, then the other hunks to review, each in the nav's order
  of goals. A goal ready to finish can instead get more work, or wait until
  later. A question you are not ready for waits until later too, `l`, and one
  an earlier question already settled takes that answer, `s` twice. Above each
  item is what its goal is
  for; enter there opens the goal. Answering moves on to the first item left.
- **The intake box** takes anything you want done, such as "Turn
  docs/todo.md into goals, one per section". Triage, an agent, sorts it into
  the repo's goals: new goals, tasks on existing ones, feedback for a goal
  being planned, or questions back to you. What the main pane showed goes with
  it, as a clue. A new goal is grilled first: answer its questions in Next,
  then approve its plan there, `a` twice, or comment on it with `c`. Work the
  intake already decides skips grilling and waits for your approval.
- **A goal's page** says where it stands and what it is for, then offers its
  running sessions, each opening straight to its steps, its actions, its
  review, its plan and its tasks, each task opening to its Claude sessions and
  their steps. A click does what `enter` does.

Tab moves between the nav, the parts of the main pane and the intake box, and
the mouse clicks and scrolls. Outside a text box:

- `i` goes to the intake box, and `h` hides the nav; dragging its edge resizes
  it
- `L` opens the scheduler's log, which is also in the menu at the nav's foot
  and opens from its footer
- 💰 Spending, in that menu, shows each day's cost against the budget, and
  what landed goals came to in lines of code per dollar, which `diatom
ledger` prints goal by goal from a ledger kept in
  `~/.local/state/diatom/landed.jsonl`
- dragging in the main pane selects text within it, and copies it on release
- `y` copies the selection, or else what has the keyboard, as cmd+c does in
  Ghostty with `keybind = performable:super+c=copy_to_clipboard`
- `U` restarts on a new release or build, once the footer says one is installed

With the terminal in the background, a notification says when something comes
to wait on you.

In review, `a`, `r` and `d` approve, reject and defer the hunk on screen, `c`
rejects it with a comment on the line under the cursor, `b` goes back through
earlier decisions, and on a fixup, `v` shows it folded into the commit it
revises. A rejection's comments become a revision task within seconds, and the
agent's fix lands as a `fixup!` commit that comes back for review.

A goal ready to finish comes up in Next. `P` merges it into the base branch,
and `F` opens it as a stack of pull requests instead, one per workstream on
`diatom/<goal>/pr/<ws>`, each based on the one before and linked into a GitHub
stack, so the merge box shows the whole stack and merging one takes the ones
below it with it; `d` only marks it
done, to land later. A goal's base is the branch `origin`'s HEAD points at,
usually `main`, whatever you have checked out, and it starts from the remote's
tip of it. The first of that stack is the pull request the goal has
had all along, on `diatom/<goal>/review`, so landing reuses it rather than
leaving a stray one behind. Goals follow their base branch as it moves: whenever
something lands on it, whether diatom pushed it or it was fetched from the
remote, the scheduler merges it into each goal's integration branch, and each
workstream takes that in before its next session. When that conflicts, an
agent resolves it and the resolution comes back for review before the goal can
land. Landing catches up with the base once more first. The goal's commits are then replayed onto the base branch's
tip on `diatom/<goal>/final`, without the merges and with fixups squashed into
the commits they revise. When the base changed the goal's own code, so the
commits no longer apply on its tip as they are, landing is still mechanical:
the conflict was resolved once, by the catch-up's agent, and reviewed. Git
records that resolution (rerere) and settles the same conflict with it when a
commit meets it again. A commit git still can't replay is squashed, with
every commit after it, into one commit of the merge you reviewed. No agent
runs and nothing new comes to review. If the result differs from the merge you
reviewed, a last commit brings it to that merge. `P` merges into the remote's base branch, then
fast-forwards your local one when that can't lose anything: never over commits
of your own, and never over uncommitted changes to the files that landed.
Nothing is stashed; otherwise you pull when ready. The base's history stays linear. A saved
landing with a merge or an unsigned commit is never reused. Every commit diatom makes is signed when
`commit.gpgSign` is set. While a goal lands, its page shows each step and the
gate's output as they come, with nothing else offered, and Next moves on. A landing that fails leaves the goal active. One whose commits fail the gate
never lands: an agent makes the gate pass, with its output shown under the
notice, and the goal comes back to Next. It stays in the nav until it is
finished: diatom watches the base branch on the remote and finishes the goal
once it holds all of the goal's changes and its checks pass.

What an action comes to stays under it until you press a key, click, or move
to another view.

Stopping never loses work. Each agent stops within seconds with its files as
they are, and the next time diatom opens it carries the agent's own Claude
session on where it stopped.

Each workstream gets a worktree under
`~/.local/share/diatom/<host>/<owner>/<repo>/goals/<goal>/worktrees/` on the
branch `diatom/<goal>/ws/<workstream>`. Every commit that passes the gate merges
into `diatom/<goal>/integration`.

## Configure

Config is TOML, in one file: `~/.config/diatom/config.toml`. The top of the
file is what every repo gets. A `[repos."<prefix>"]` block below it covers the
repos whose name starts with that prefix, and the longest prefix wins:

```toml
[repos."github.com/goodship-io"]       # every repo of the organisation
[repos."github.com/goodship-io/web"]   # that one repo
```

`profiles` and `autoUpdate` are yours, not a repo's, so they are set once, at
the top of the file. diatom writes this file itself and explains every lever in
it. The built-in defaults are in
[`internal/config/defaults.toml`](internal/config/defaults.toml).

Clicking a repo's heading in the nav opens a page that sets its levers for you.

diatom reads the config once, when it starts. A change takes effect the next
time it starts, which `U` does without losing any running session, so a
mistake saved mid-run can't stop the scheduler: diatom refuses to start on it
instead, naming the file and line.

Every repo needs a gate, the check every commit must pass. A repo that sets
none gets the one `[gates]` names for its kind of project: go (a `go.mod`),
node (`package.json`), deno (`deno.json`), rust (`Cargo.toml`) or python
(`pyproject.toml`). Each kind has a default, so most repos need nothing set.
A repo of several kinds takes the first one's, and a repo of no kind gets no
gate: diatom opens on it either way, and asks for one when work on it starts.

```toml
gate = "mage ci:check"            # this repo's gate
gateAttempts = 3                  # gate failures sent back before a retry at more effort
fix = "mage ci:fix"               # formats and regenerates before the gate; agents never run it
gateTimeout = "5m"                # the fix and gate running longer are stuck, and fail
commandTimeout = "2m"             # an agent's command running longer is stopped
autoApprove = ["*_test.go"]       # files whose hunks are approved without review
maxSessions = 1                   # agent sessions at once in this repo; merges without an agent run beside them
maxBatch = 5                      # tasks per session, following chains of dependent tasks
chainContext = 100000             # context, in tokens, past which a session's other tasks go to fresh ones
commitCheck = "project-standards commit-msg"   # lints a commit message file; the repo's commit-msg hook by default
instructions = ["~/notes/go.md"] # more files for every agent's system prompt
skills = ["grill-me", "grilling"] # skills every session may load: names in ~/.claude/skills, or paths
editor = "nvim"                   # what the reviewer's o opens a hunk's file in, at its line ("code" works too)
land = "merge"                    # how goals land: "merge" into their base, "prs"; unset offers both
tickets = "linear"                # the repo's tracker: every goal then needs a ticket, and triage asks for one
maxConnectors = 2                 # MCP servers one session may carry; 0 doesn't cap them

[budget]                          # dollars; once one is spent, nothing new starts
day = 50                          # today
week = 200                        # the last 7 days
month = 600                       # the last 30 days

[gates]                           # the gate of each kind of repo that sets none
go = "mage ci:check"
node = "npm test"

[fixes]                           # the fix of each kind of repo that sets none
go = "mage ci:fix"

[mcpServers.docs]                 # adds to the servers the repo's .mcp.json declares
command = "docs-mcp"
purpose = "the API docs"          # one line; how an agent knows to ask for it
```

Agent sessions load none of your own Claude Code settings, skills, plugins or
MCP servers (ADR 0011). They get the instruction files above, the `AGENTS.md`
of every directory from your home directory down to the repo's, the repo's
`CLAUDE.md`, project settings and `.mcp.json`, and the skills above and in
their profile. Any config file in the walk-up can set `skills`, `instructions`
and `mcpServers`, `~/.config/diatom/config.toml` for every repo; a nearer
file's list replaces a further one's, while MCP servers add up by name. A
nested `AGENTS.md`, such as `internal/engine/AGENTS.md`, isn't loaded: the
prompt names it for the agent to read before working in that directory.

No session starts with an MCP server (ADR 0013). The catalog is the repo's own
`.mcp.json`, so a repo that already declares its servers declares them nowhere
else; `[mcpServers.<name>]` merges on top of it by name, which is how a server
gets a `purpose` or how one only diatom should see is added. Every prompt lists
the catalog by name and purpose, which costs a line each, but a server's tools
are loaded only for the sessions that need them, which is what costs context. A
plan gives a task `mcpServers` when the data it works from is live, and an
agent that finds it needs one runs `diatom task connect`: the session ends, and
diatom runs the batch again with that server. A batch carries the union of its
tasks' servers, up to `maxConnectors`. The one exception is the tracker: when
`tickets` names a server in the catalog, every triage and grilling session
carries it, since each goal they hand in needs a ticket and they can open one
themselves.

Every goal has one pull request, on `diatom/<goal>/review` (ADR 0014). Diatom
pushes that branch after each integration, so your work is on the remote while
it is made. Checks that only run on a pull request are the agents' blind spot:
the gate runs in the worktree. An agent that needs them runs `diatom task ci`.
Diatom opens the pull request as a draft if it has none, waits for the checks
and puts the result, with what the failing ones printed, on the task; the task
runs again with it. A `--label <name>` on the ask goes on the pull request for
that run and comes off with the verdict, for repos whose workflows key off
one. After three rounds a failing check becomes a question, so
nothing spins on a flaky job. Agents may read with `gh pr view`, `gh pr checks`
and `gh api` without a body; every gh command that writes is blocked, and only
you ever merge.

When a tracker names the branch for its ticket, as Linear does, give the goal
that name and its pull request lives there instead: `-branch <name>` on
`diatom task new-goal`, or `branch:` in the goal's `goal.yaml`.

Pull requests are titled the way the repos that lint titles want:
`[feat](DIP-4117): what the goal is`. The type is the strongest Conventional
Commits type among the goal's own commits, and the scope is the goal's ticket,
from `-ticket <id>` or `ticket:` in its `goal.yaml`. Either part is left out
when it is missing. Set `tickets = "linear"` and a goal without a ticket is
refused, so triage asks you for one before it starts the goal. You are
assigned to every pull request diatom opens, since only you merge them.

Only `~/.config/diatom/config.toml` may set these:

```toml
autoUpdate = true                 # install new releases; U restarts on one

[profiles.implementation]
model = "opus"
effort = "medium"
maxTurns = 300

[profiles.planning]
skills = ["grilling"]             # names in ~/.claude/skills, or paths
```
