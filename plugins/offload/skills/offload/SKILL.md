---
name: offload
description: Delegate mechanical work to opencode's best free model instead of doing it with primary tokens. Use when the user says "offload this", "give this to opencode", "use the free worker", "do this without burning tokens", or when a task is bulky but low-judgement (sweeps, inventories, boilerplate, repetitive edits across many files).
when_to_use: Reach for this when a task is large in volume but low in judgement, and the cost of verifying the result is clearly less than the cost of doing it directly. Do NOT reach for it for architecture decisions, subtle debugging, security-sensitive edits, or anything where a wrong answer is expensive to detect.
allowed-tools: Bash(command:*), Bash(git:*), Bash(ls:*), Bash(cat:*), Bash(uname:*), Bash(oc-worker:*), Read, Write, AskUserQuestion
---

# offload — free worker via opencode

A parallel worker that costs zero primary tokens. It runs on opencode's free
tier, can read and write files in the working directory, and reports back a
compact digest. You review its work the same way you'd review any subagent's.

## Preflight

- opencode: !`command -v opencode >/dev/null 2>&1 && opencode --version 2>/dev/null || echo MISSING`
- jq:       !`command -v jq >/dev/null 2>&1 && echo yes || echo MISSING`
- os:       !`uname -s 2>/dev/null || echo Windows`
- pkgmgrs:  !`o=""; for c in brew apt-get dnf pacman apk zypper npm pnpm bun curl choco scoop winget; do command -v "$c" >/dev/null 2>&1 && o="$o $c"; done; echo "${o:-none detected}"`
- worker:   !`for p in "${CLAUDE_PLUGIN_ROOT:-/nonexistent}/bin/oc-worker" "$(ls -dt "$HOME"/.claude/plugins/cache/*/offload/*/bin/oc-worker 2>/dev/null | head -1)" "$HOME/.claude/skills/offload/bin/oc-worker" "$(command -v oc-worker 2>/dev/null)"; do [ -n "$p" ] && [ -x "$p" ] && { echo "$p"; exit 0; }; done; echo MISSING`
- model:    !`cat "$HOME/.cache/oc-worker/chosen-model" 2>/dev/null || echo "unprobed"`
- git:      !`if git rev-parse --git-dir >/dev/null 2>&1; then b=$(git symbolic-ref --short HEAD 2>/dev/null || echo DETACHED); if git rev-parse HEAD >/dev/null 2>&1; then echo "$b"; else echo "UNBORN ($b, no commits yet)"; fi; else echo "not a repo"; fi`
- dirty:    !`git rev-parse --git-dir >/dev/null 2>&1 && git status --porcelain 2>/dev/null | wc -l | tr -d ' ' || echo n/a`

Read those; don't re-run them.

`worker:` is the **resolved absolute path** to the dispatcher. Use that exact
string in every command below — the install location differs between a plugin
install and a manual one, so never hardcode a path. Running it may raise a
one-time permission prompt, since that path depends on where the plugin landed.
Approving it once is enough.

## When a dependency is missing

**The worker is an optimization, never a blocker.** If it is unavailable, do
the task yourself with your own tools and tell the user plainly that the
offload did not happen. Never silently skip requested work, and never report a
task as done when nothing ran.

Do not install anything unprompted — installing software is not reversible from
the user's side. Offer it via AskUserQuestion, always including a "skip, just do
it yourself" option, and run only what they pick.

**Offer only commands whose package manager appears in `pkgmgrs:`.** Never
suggest `brew` on a machine without it, or an `apt-get` line on macOS. If
`pkgmgrs:` shows nothing usable, say so and do the task yourself.

### Installing opencode

These are the methods opencode itself supports (`opencode upgrade --method`):
`curl`, `npm`, `pnpm`, `bun`, `brew`, `choco`, `scoop`.

| `os:` | Offer, in this order, skipping any manager not in `pkgmgrs:` |
|---|---|
| `Darwin` | `brew install sst/tap/opencode` → `curl -fsSL https://opencode.ai/install \| bash` → `npm i -g opencode-ai` |
| `Linux` | `curl -fsSL https://opencode.ai/install \| bash` → `brew install sst/tap/opencode` → `npm i -g opencode-ai` |
| `MINGW*` / `MSYS*` / `CYGWIN*` / `Windows` | `scoop install opencode` → `choco install opencode` → `npm i -g opencode-ai` |

`npm i -g opencode-ai` works anywhere Node is present and is the safest
cross-platform fallback. Prefer a native package manager when one is available,
since that keeps `opencode upgrade` working cleanly afterwards.

### Installing jq

| `os:` | Offer, if present in `pkgmgrs:` |
|---|---|
| `Darwin` | `brew install jq` |
| `Linux` | whichever is detected: `apt-get install -y jq`, `dnf install -y jq`, `pacman -S --noconfirm jq`, `apk add jq`, `zypper install -y jq` |
| Windows | `scoop install jq`, `choco install jq`, or `winget install jqlang.jq` |

Linux system managers usually need `sudo`. Say so in the offer rather than
silently prefixing it — let the user decide.

### Other preflight states

| Preflight | What to do |
|---|---|
| `worker: MISSING` | The plugin is installed but `bin/oc-worker` is absent or not executable. Do not improvise a replacement — report it and suggest `claude plugin update offload@ai-skills`. |
| `model: unprobed` | Run `<worker> probe` once, then continue. Mention it took a moment. |
| `os: Windows`, everything else MISSING | Inline `!` probes need bash. Without Git Bash they all fail at once. Say the skill needs a bash-capable shell instead of reporting a pile of missing dependencies. |

If the worker runs but exits with `no free model reachable`, opencode's free
tier is down or rate-limited. Say so in one line, then do the task yourself.

## Safety gate — the worker writes to the repo

It runs with `--auto`, so it can edit tracked files without asking. Before
dispatching anything that writes:

- **`dirty: 0` and a real git branch** → safe. Any damage is one
  `git checkout -- .` away. Proceed.
- **`dirty` is non-zero** → the user has uncommitted work that a bad edit would
  bury. Say so in one line and ask whether to commit/stash first, or to run the
  task read-only. Do not dispatch a writing task over dirty state silently.
- **`git: not a repo`** or **`git: UNBORN`** → no undo exists. A repo with zero
  commits has nothing to revert to, so treat it exactly like a non-repo: only
  dispatch read-only tasks unless the user explicitly accepts the risk.

## Dispatching

1. **Write the brief to a file** — never inline a long prompt as a shell
   argument. `Write` it to `/tmp/oc-task-<short-slug>.md`. Free models are
   literal: state the goal, the exact files in scope, the output format, and
   what NOT to touch.

2. **Run it.** The default model (`deepseek-v4-flash-free`, which is also
   opencode's own default) is fast — measured 9s and 32s on two small tasks.
   Run small jobs in the **foreground** and use the result immediately.

   Switch to `run_in_background: true` when the job is genuinely big (many
   files, long analysis), or when the preflight shows a **fallback** model is
   in use: `nemotron-3-ultra-free` took 380s on that same 9s task and has blown
   a 420s ceiling elsewhere. `--timeout 900` is the default and is sized for
   those slow fallbacks, not for flash.

   ```
   <worker> run \
     --task-file /tmp/oc-task-<slug>.md \
     --dir <repo root> \
     --timeout 900
   ```

3. **Read only the digest.** The command prints it on completion: model,
   status, wall time, cost, tools used, files changed, and the last 30 lines of
   output. The full event stream stays on disk.

   **Never `Read` the `raw.jsonl`.** It contains every tool result the worker
   saw and will cost more tokens than the task saved. If the digest is
   insufficient, `grep` the specific thing you need out of it.

## Verifying — this is the part that makes it dependable

The worker is a weak model. Treat its output as a draft, never as done.

- If `files changed` is non-empty, review the actual diff with `git diff`
  before telling the user it worked. You own the result.
- If it changed files you didn't put in scope, that's a failed run — revert
  with `git checkout -- <paths>` and report it, don't silently keep the parts
  that look fine.
- If `status` is `TIMEOUT` or `FAILED`, say so plainly with the wall time.
  Don't retry more than once, and don't quietly finish the job yourself while
  implying the worker did it.
- Report honestly what the worker did versus what you did.

## What to send it

Good fits — bulky, mechanical, cheap to check:

- sweeps and inventories ("every file that imports X", TODO/FIXME censuses)
- repetitive mechanical edits across many files (rename a config key
  everywhere, add a missing header to 40 files)
- boilerplate: test scaffolds, type stubs, docstrings, fixtures
- summarizing large logs or generated output down to a few lines

Keep for yourself — judgement-heavy, or expensive to verify:

- architecture and design decisions
- subtle bugs, race conditions, anything needing real reasoning
- security-sensitive code, auth, crypto, migrations
- anything touching money, user data, or production config
- work where you'd have to re-read everything to check it — that's a net loss

## Cost accounting

The digest prints the worker's own token count and cost (`$0` on the free
tier). Your primary-token spend for a dispatched task is roughly: this skill
body + the brief you wrote + ~35 lines of digest. If a task wouldn't have cost
you more than that, just do it yourself.
