# triage — design

Status: v0.1.0 built.

## Why

Bugs in upper environments (dev, test, UAT, prod) are rarely about one piece. They sit somewhere along a chain: DNS, CDN, proxy, gateway, app, config, secrets, database, third-party APIs. Many devs understand each piece alone but have never had to reason about the whole chain under pressure.

`triage` gathers the context, finds the chain, works out where along it things break, and explains the mechanism when the dev wants it. It works for any repo and any level of experience.

## Who

Anyone, on any repo. Assume a capable dev who may never have seen the whole chain working together. Never talk down. They're likely stressed: keep output short.

## Start

`/triage` from the repo root.

- `.triage/triage.md` exists → "Found triage notes for <project>. New incident, or continuing <latest>?"
- Otherwise → full setup (below).

## Interview

Scale it to urgency. When prod is down, ask the essentials, start looking, and fill in the rest as you go.

**Essentials, always:**
1. **Project.** Never assume, even if the folder holds only one.
2. **Environment.** local / dev / test / UAT / prod / other.
3. **Symptom.** What's broken, for whom, and how bad.
4. **When it started.** After a recent release? Random or intermittent? Any new facts (infra change, traffic spike, a dependency's outage, rotated cert or secret)?
5. **Verbosity for this incident:** "Want the *why* as we go, or just the diagnosis steps?" They can switch any time. Saved per incident.

**When not urgent, also:** error messages and IDs, repro steps, who reported it, what's already been tried.

## Discovery

Read what's in the repo, then confirm. Never assume.

- **Pipelines:** GitHub Actions, Azure Pipelines, GitLab CI, Jenkins…
- **Infra:** Terraform, Bicep/ARM, CloudFormation/CDK, Helm, k8s manifests, Docker
- **Observability:** Datadog, App Insights, New Relic, Sentry, CloudWatch…
- **Config:** per-environment settings, feature flags, secret references (never values)

Confirm in one short block:

> Looks like: Azure App Service behind Front Door, Azure SQL, Key Vault, Datadog APM. Deploys via GitHub Actions to dev → uat → prod. Right?

### The chain

Build the request path for the environment in question and keep it in `triage.md`:

```
browser → DNS → Front Door (TLS ends here) → App Service → Key Vault
                                                       → Azure SQL
                                                       → Payments API (3rd party)
```

Triage means **finding where on the chain it breaks**. Every check is framed that way: "Front Door logs show 200s, so the request got that far."

## Access

Check, without changing anything:
- **CLIs installed:** `az`, `aws`, `gcloud`, `kubectl`, `gh`, `datadog-ci`…
- **Logged in, and to the right tenant/account/subscription:** `az account show`, `aws sts get-caller-identity`…
- **Can reach this environment:** one cheap read (list the resource, read one log line).

Then offer:
1. **"I'll start looking."** When access is there.
2. **"Here's what to request."** A short list of read-only roles, scoped to that environment, with why each one is needed. Ready to paste into a ticket.
3. **"Walk me through it."** Same steps, done by the dev: "Azure portal → App Service `shop-uat` → Log stream → filter on 5xx…" Offered any time, including when the dev just wants to do it themselves.

## Hard rules

- **Read-only in every non-local environment.** Logs, metrics, config, deploy history. Never restart, scale, change config, redeploy, or write data, even if it would obviously fix the problem. A needed fix is written as a command for the dev to run.
- **Ask only for read-only roles** (Reader, Log Analytics Reader, read-only API keys). Never Contributor/Admin.
- **Redact.** Never write secrets, tokens, connection strings, or personal data into any triage file. Summarise log lines; don't paste raw ones containing them.

### Credentials

Prefer the CLI's own login (`az login`, `aws sso login`): no secrets ever pass through the conversation.

When a raw key is needed (e.g. Datadog API/app keys), the dev puts it in `.triage/.env` (gitignored). Load it per command (`set -a; . .triage/.env; set +a; …`).
- Never print, echo, or log values.
- Never copy them into triage files.
- Tell the dev once: anything a command prints ends up in the conversation, so commands are written not to print keys.

## Explaining the why

When verbosity is on:
- **Explain the mechanism only when it changes what to check.** One or two lines, before the step it supports.
- **Use their chain, not a textbook.** "Front Door ends TLS, so the app sees `http` and builds `http://` redirect URLs. That's your mixed-content error."
- **Show how the parts interact.** Most upper-environment bugs are a hand-off between two pieces: proxy ↔ app headers, app ↔ pool ↔ database, cache ↔ deploy.
- **Common mechanisms to have ready:** CORS and proxies (`Origin`, `X-Forwarded-*`, host rewrites), where TLS ends, DNS and caching, connection pools and timeouts, health checks, config and secret drift between environments, cold starts, rate limits.

With verbosity off: steps and findings only.

## Files

```
.triage/
  triage.md                          # committed: project knowledge + history
  2026-11-11-checkout-500s.md        # gitignored: one incident
  .env                               # gitignored: optional keys
```

`/triage` adds `.triage/*` and `!.triage/triage.md` to `.gitignore` on first run, and says so.

**triage.md**
```
# <project> triage

## Landscape
<hosting, services, observability, deploy flow>

## Environments
| env | where | how to reach | notes |

## Chains
<request path per env where they differ>

## Access
<CLIs, roles needed per env. No secrets.>

## Known problem spots
- <symptom> → <cause> → <where to look first>. Seen: 2026-11-11, 2026-09-02

## History
| date | env | symptom | cause | fix | file |
```

**Incident file:** symptom, environment, timeline, verbosity, chain position, checks done and results, hypotheses (kept / ruled out), resolution, follow-ups.

## Over time

- **New incident:** read "Known problem spots" first and check those before anything else.
- **On resolve:** add a row to History. If it could happen again, add or update a Known problem spot.
- **Cleanup**, offered at two moments. No age threshold. Never delete without asking.
  - **Resolved this session:** once History and Known problem spots are updated, offer to remove that incident's file.
  - **Start of a new session, old files found:** list them. Resolved ones → offer to remove. Unresolved ones → ask: still open, resolved elsewhere, or abandoned? Record the outcome in History, then offer to remove.
  - Before any delete, make sure the lesson is in `triage.md`.
- **Stale knowledge:** when discovery contradicts `triage.md` (a new service, a moved host), update it and say so in one line.

## Decided

- **Cleanup** is triggered by events (resolved this session, or old files found on a new run), not by age.
- **No names in `triage.md`.** Who ran an incident is personal data in a committed file.
