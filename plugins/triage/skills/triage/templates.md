# triage templates

Keep entries short. No secrets, keys, connection strings, or personal data.

## .triage/triage.md

```markdown
# <project> triage

## Landscape
<hosting, main services, data stores, third parties, observability>
<deploy flow: pipeline → environments>

## Environments
| env | where | how to reach | notes |
|---|---|---|---|
| dev | <subscription/account, region> | <portal path / CLI context> | |

## Chains
<request path per environment; note where envs differ>

## Access
| env | CLI | read-only roles needed | notes |
|---|---|---|---|

## Known problem spots
- **<symptom>** → <cause> → check <where first>. Seen: <YYYY-MM-DD>

## History
| date | env | symptom | cause | fix | file |
|---|---|---|---|---|---|
```

## .triage/YYYY-MM-DD-<slug>.md

```markdown
# <short symptom> — <env>

- **Status:** open | resolved | abandoned
- **Verbosity:** explain | steps
- **Started:** <when, and after what: release / random / new fact>
- **Impact:** <who, how bad>

## Chain
<chain for this env, with the suspected break marked>

## Checks
- <check> → <result> → <what it tells us>

## Hypotheses
- [ ] <open>
- [x] ~~<ruled out>~~ — <why>

## Resolution
<cause, fix, who ran the fix (role, not name)>

## Follow-ups
- <prevent recurrence, alerting gaps, docs>
```
