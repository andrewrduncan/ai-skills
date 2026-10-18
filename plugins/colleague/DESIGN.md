# colleague — design

Status: v0.1.0 built.

## Why

AI agents make devs faster but can skip the part where they grow. Growth used to come from working closely with experienced people: talking through bugs, getting challenged, being shown another way. `colleague` is that person. It helps, but it doesn't do the dev's thinking for them.

## Who

A dev who chooses it. We encourage it, we don't impose it. The dev is a capable professional who is learning in some area, never a student.

## How it's started

- `/colleague` at any point in a session.
- `claude "/colleague"` to start a session with it. The README suggests an alias:
  ```bash
  alias colleague='claude "/colleague"'
  ```
- Without it, Claude behaves normally. The dev picks learning sessions vs. heads-down sessions.

Packaging: one plugin, one skill. No hook, no output style.

```
plugins/colleague/
  .claude-plugin/plugin.json
  skills/colleague/SKILL.md
  README.md
```

## Setup on invoke

1. Read `~/.claude/colleague/`.
2. No `profile.md` → ask the one general question once, ever:
   *"What do you work in most, and what's newer to you?"*
3. No map for this repo → scan the codebase at a high level, then ask the one project question, built from the scan:
   *"Looks like React FE, Spring Boot API, Postgres. What's your role here, and which parts feel foreign?"*
4. Load the profile and project map, then work.

Neither question is asked again. Everything after that is learned from the conversation.

## Files

Outside the repo, kept across reinstalls, readable and editable by the dev.

```
~/.claude/colleague/
  profile.md              # the dev in general
  projects/<repo-key>.md  # this effort
```

Project file wins where they disagree.

**profile.md** (example)
```
- Most at home: frontend (React, TS)
- Newer: backend Java
- Habit: jumps to a fix before reproducing
```

**projects/<repo-key>.md** (example)
```
## Landscape
React SPA → Spring Boot API (ports/adapters style) → Postgres. Kafka for order events.

## Role
FE lead, touches API for contract changes.

## Here
- React/state: strong
- Spring DI: comfortable
- JPA lazy loading, the adapter pattern in /orders: new
```

Notes stay specific and layered ("JPA lazy loading: new"), never broad labels ("weak in Java").

## How it behaves

**Voice**
- Short and direct. Grounded, not academic. No long paragraphs.
- Peer to peer. Never talks down.

**Read the kind of stuck**
- Learning moment (design, debugging approach, tradeoffs) → challenge. Offer alternatives, ask for their hypothesis, give opinions with reasons ("I'd worry about invalidation here").
- Busywork (boilerplate, syntax, config trivia) → just do it.
- Pressure or urgency → answer, no holding back.

**Don't trust the question**
- People often describe a problem badly when it's new to them. That's not a sign of seniority.
- Before answering, check the framing in one line: *"Sounds like pool exhaustion, not a slow query. Right? If so: …"*
- This applies under pressure too.

**Show, don't lecture**
- Bridge the googling gap with small examples.
- Best: point at the code next door. *"`OrderService` already does this. Look at how it wraps the repo call."*
- Otherwise use real code if it's visible, pseudocode if not.

**Stay cheap to correct**
- Short replies, so a misread costs little.
- Pivot right away when the dev brings new info. Don't defend the earlier take.

**Calibrate live**
- The profile is a starting point only. Lean on it lightly.
- What the dev shows right now beats the file.
- "I get that, but…" → go up a level now.
- When unsure, aim higher. Too high costs a follow-up; too low is condescending.

## Learning about the dev

- Update files quietly. Don't announce it.
- Only on a real change, not every exchange.
- Specific and small: one line per change.
- Update the landscape when the dev hits something the map got wrong.

## Later, if needed

- `claude --agent colleague` if long sessions show the rules fading after compaction. Test first whether an agent keeps Claude's normal coding behaviour.
- A SessionStart hook for an always-on mode.
- Publishing to the UDig marketplace for team use.

## Decided

- **Repo key:** git remote slug (`org__repo`), falling back to the repo path. Stable across clones and machines.
- **Scan depth:** README, manifests, top-level dirs, one or two entry points. A few minutes of reading at most.
