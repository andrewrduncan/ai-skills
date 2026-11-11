# ai-skills

Claude Code skills, packaged as an installable marketplace.

## Install

```bash
claude plugin marketplace add andrewrduncan/ai-skills
claude plugin install offload@ai-skills
claude plugin install colleague@ai-skills
claude plugin install triage@ai-skills
```

## Plugins

### `triage` — triage bugs in upper environments

Run `/triage` when something's broken in dev, test, UAT or prod. It interviews
you for context, maps the environment's request chain from your pipelines and
infra code, checks your access, and investigates **read-only**. It explains
*why* things break when you want that, or just gives steps when you don't.
Project knowledge and incident history build up in `.triage/triage.md`, so the
next incident starts with known problem spots.

See [plugins/triage/README.md](plugins/triage/README.md).

### `colleague` — an experienced colleague for the session

Start a session with `/colleague` and Claude works like the experienced
coworker you learned from: it challenges your thinking, offers alternatives,
shows small examples (from your own codebase when it can), and answers straight
when you're under pressure. It helps you grow instead of doing your thinking
for you.

It learns where you're strong and where you're new, per repo, in plain
Markdown files under `~/.claude/colleague/` that you can read and edit.

See [plugins/colleague/README.md](plugins/colleague/README.md).

### `offload` — free worker via opencode

Delegates bulky, low-judgement work to [opencode](https://opencode.ai)'s free
tier so it costs **zero primary Claude tokens**. Claude writes a brief, the
worker executes it, and only a ~13-line digest comes back.

```
── worker result ─────────────────────────────
model:   opencode/deepseek-v4-flash-free
status:  ok
wall:    9s
cost:    $0   (worker tokens: 27003)
tools:   4×edit 1×read
── files changed ─────────────────────────────
 M target.py | 4 ++++
```

**Requirements:** [`opencode`](https://opencode.ai) and `jq` on `PATH`.

```bash
brew install sst/tap/opencode jq
```

No API key or login is needed. opencode's free Zen models are reachable
unauthenticated.

If either is missing, the skill offers to install it (with your consent) and
otherwise **does the task normally and tells you the offload did not happen**.
It never silently skips requested work.

The preflight detects the OS (`uname -s`) and which package managers are
actually present, then offers only commands that can work on that machine —
`brew` on macOS, the curl installer or the native system manager on Linux,
`scoop`/`choco` on Windows, and `npm i -g opencode-ai` as a cross-platform
fallback. These are the methods opencode itself supports, per
`opencode upgrade --method`: `curl`, `npm`, `pnpm`, `bun`, `brew`, `choco`,
`scoop`.

Note that inline preflight probes run under bash, so on Windows the skill
needs a bash-capable shell (Git Bash / WSL).

**Good fits:** sweeps and inventories, repetitive mechanical edits across many
files, boilerplate (test scaffolds, stubs, docstrings), summarizing large logs.

**Keep for Claude:** architecture decisions, subtle debugging, security-
sensitive code, anything where verifying the answer costs more than writing it.

#### How it works

`bin/oc-worker` wraps `opencode run`, captures the full JSON event stream to
`~/.cache/oc-worker/<run>/raw.jsonl`, and prints only a compact digest. Because
the worker can write files, it records `git status` before and after so the
caller can see exactly what changed and revert precisely.

```bash
oc-worker run --task-file brief.md --dir /path/to/repo [--model M] [--timeout S]
oc-worker probe      # re-test which free models answer; re-cache the pick
oc-worker last       # re-print the most recent digest
```

#### Model selection

All four candidates were benchmarked head-to-head on an identical 4-function
docstring task — same repo, same brief, every diff reviewed for correctness and
scope. All four produced correct docstrings and touched no other file. They
differ only in speed:

| # | Model | Wall | Tools | Notes |
|---|---|---|---|---|
| 1 | `deepseek-v4-flash-free` | **9s** | 4×edit 1×read | opencode's own default |
| 2 | `mimo-v2.5-free` | 78s | 4×edit 1×read | |
| 3 | `laguna-s-2.1-free` | 98s | 4×edit 2×read | |
| 4 | `nemotron-3-ultra-free` | 380s | 4×edit 2×read | also blew a 420s ceiling on a bug-review task |

The chain falls through in that order, and `oc-worker probe` re-picks if the
top choice stops answering.

Excluded: `north-mini-code-free` is listed by `opencode models` but returns
"not supported"; `longcat-2.0-free` and `ling-3.0-tiny-free` return malformed
output.

OpenRouter's `:free` models are *not* used — they return "No endpoints
available matching your guardrail restrictions and data policy" unless the
account's privacy settings permit them.

#### Safety

The worker runs with `opencode --auto`, which auto-approves permissions. This
is **required** headlessly: without it opencode blocks forever on a permission
prompt and returns nothing. The consequence is that it can edit tracked files
unsupervised, so the skill gates on git state:

| State | Behavior |
|---|---|
| clean git tree | dispatch freely — `git checkout -- .` undoes anything |
| dirty tree | ask before dispatching a writing task |
| not a git repo | read-only tasks only |

Claude is instructed to review the actual diff before reporting success, and to
revert runs that touch files outside the stated scope.

#### Status

Verified end to end: skill loads, preflight resolves, dispatch returns a
correct digest, read-only tasks respect scope, write tasks produce correct
diffs. Tested on two small tasks against one repo — treat the model rankings
below the top entry as unproven.

## License

MIT
