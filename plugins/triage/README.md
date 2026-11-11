# triage

Triage bugs in upper environments (dev, test, UAT, prod). It interviews you for
context, maps the environment's request chain from your pipelines and infra
code, checks your access, and investigates **read-only**. It explains why
things break when you want that, and stays out of the way when you don't.

## Install

```bash
/plugin install triage --marketplace andrewrduncan/ai-skills
```

## Start

From the repo root:

```bash
/triage
```

Or just describe the problem: "UAT login is broken, help me triage."

## What happens

1. **Interview.** Project, environment, symptom, when it started (recent
   release, random, anything new), and whether you want the *why* explained or
   just the steps. When you're under pressure, it asks only the essentials and
   starts looking.
2. **Discovery.** Reads pipelines, infra code and config, then checks its
   reading with you: "Looks like App Service behind Front Door, Azure SQL,
   Datadog. Right?"
3. **The chain.** Maps the request path for that environment. Triage is
   finding where along it things break.
4. **Access.** Checks which CLIs you have and whether they're logged in to the
   right place. Then it either starts looking, writes up the read-only roles to
   request, or walks you through the checks by hand.
5. **Close.** Records what happened and where to look next time.

## Safety

- **Read-only** in every non-local environment. It never restarts, scales,
  redeploys or changes config. Fixes are written for you to run.
- **Cloud CLI commands are not pre-approved.** You'll see a prompt for each
  `az`/`aws`/`kubectl` call. That's deliberate: you see everything that
  touches your environments.
- **No secrets in files.** Prefer `az login` / `aws sso login`. If a raw key is
  needed, put it in `.triage/.env` yourself. It's gitignored, loaded per
  command, and never printed.

## Files

```
.triage/
  triage.md                    # committed: project knowledge + history
  2026-11-11-checkout-500s.md  # gitignored: one incident
  .env                         # gitignored: optional keys
```

`triage.md` builds up over time: landscape, environments, request chains,
access needs, **known problem spots**, and a history of incidents. New
incidents check the known problem spots first.

Incident files are offered for cleanup once resolved, or when a later session
finds them, after their lesson is saved to `triage.md`.

## How it works

See [DESIGN.md](DESIGN.md).
