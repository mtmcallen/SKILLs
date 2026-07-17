# Output Template

Use this structure for every MOB Jira analysis response.

---

# [MOB-XXX] Ticket Title

**Epic:** [parent epic key and name]  
**Linked backend ticket:** [CIP-XXXX or none]  
**Backend status:** [Not started | In progress | Done — based on banff grep + Jira status]

## Summary

[One sentence: what the user gets]

## Current state

[What exists in code today. Cite key files. What is missing.]

## Can mobile get started?

**Short answer:** [Yes partially / No — blocked]

| Work | iOS | Android | Blocked by backend? |
|------|-----|---------|---------------------|
| ... | ... | ... | ... |

## iOS work (SolarCS/iOrchid)

### Files to change

| File | Change |
|------|--------|
| `path/to/file.swift` | [specific change] |

### Logic notes

[Non-obvious behavior: state machine, delegate patterns, Realm schema, etc.]

### Tests

- [ ] Unit: `...`
- [ ] UI: `...`
- [ ] Integration mocks: `...`

## Android work (SolarCS/AndroidOrchid)

[Same structure, or: **Out of scope** — reason]

## CHAI / banff work

**Jira:** [CIP-XXXX]

### CP configuration

| Field | Type | UI location |
|-------|------|-------------|
| ... | ... | CareProviderSettings.vue |

### API changes

#### READ params (mobile consumes)

| Param | Type | Endpoint | Inclusion rules |
|-------|------|----------|-----------------|
| ... | ... | ... | ... |

#### WRITE params (mobile sends)

| Param | Type | Endpoints | When sent |
|-------|------|-----------|-----------|
| ... | ... | ... | ... |

#### Backend behavior changes

- [ ] Upload validation: ...
- [ ] Patient side effects: ...
- [ ] Persistence on interaction: ...
- [ ] Web parity (RoundingBanner.vue): ...

### banff files to change

| File | Change |
|------|--------|
| ... | ... |

## Carenode work

[Only if applicable — otherwise: "None identified"]

## API contract (copy-paste for CHAI)

> **MOB-XXX — Mobile params needed**
>
> 1. **READ:** `param_name` (boolean) on [endpoint]
> 2. **WRITE:** `param_name` (boolean) on [endpoints]
> 3. **Behavior:** [validation / side effects]

## Dependencies & sequencing

```
[CIP-XXXX banff] → [MOB-XXX iOS] → [MOB-XXX Android if applicable]
```

**Related tickets:** [sibling MOB tickets that touch same files]

## Test plan

1. [Maps to acceptance criterion 1]
2. [Maps to acceptance criterion 2]

## Open questions

1. [Param naming confirmation]
2. [Reporting requirements]
3. [Web parity timing]

---
