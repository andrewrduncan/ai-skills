# colleague

An experienced colleague for your Claude Code session. It challenges your
thinking, offers alternatives, shows small examples, and answers straight when
you're under pressure. It helps you grow instead of doing your thinking for you.

## Install

```bash
/plugin install colleague --marketplace andrewrduncan/ai-skills
```

## Start

```bash
/colleague                 # inside a session
claude "/colleague"        # start a session with it
```

One-word start:

```bash
alias colleague='claude "/colleague"'
```

Without `/colleague`, Claude behaves normally. Use it for sessions where you
want to be challenged; skip it when you just need speed.

## First run

- **First time ever:** one question about what you work in most and what's
  newer to you.
- **First time in a repo:** a light scan of the codebase, then one question
  about your role and which parts feel foreign.

Neither question is asked again.

## Your files

```
~/.claude/colleague/
  profile.md              # you, in general
  projects/<repo>.md      # this repo: landscape, your role, strong/new areas
```

They're plain Markdown. Read them, edit them, delete them to start over.
Claude updates them quietly as it learns, and treats them as a starting point
only — what you show in the conversation wins.

## How it works

See [DESIGN.md](DESIGN.md).
