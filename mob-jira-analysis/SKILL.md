---
name: mob-jira-analysis
description: >-
  Analyze Mobile (MOB) Jira tickets against SolarCS/banff, SolarCS/iOrchid, and
  SolarCS/AndroidOrchid to produce implementation plans: iOS/Android mobile work,
  backend params needed from CHAI (banff) or Carenode, dependencies, and
  blockers. Use when the user provides a MOB Jira ticket, asks what mobile needs
  to do, what backend params are required, or wants story details for ambient
  listening / Orchid mobile work.
---

# MOB Jira Ticket Analysis

Analyze a MOB Jira ticket and produce an actionable implementation plan across mobile repos and backend dependencies.

## When to use

- User gives a MOB Jira URL or key (e.g. `MOB-262`)
- User asks what mobile needs to do for a ticket
- User asks what params/backend work CHAI or Carenode must deliver
- User wants to enrich a MOB story with technical details

## Repositories

| Repo | GitHub | Role | Team |
|------|--------|------|------|
| banff | `SolarCS/banff` | Backend API, CP config, Evolve web rounding | **CHAI** |
| iOrchid | `SolarCS/iOrchid` | iOS Orchid app | **Mobile** |
| AndroidOrchid | `SolarCS/AndroidOrchid` | Android Orchid app | **Mobile** |

**Platform rule:** Source code lives on GitHub. Do not look for implementation in GitLab.

## Workflow

Copy this checklist and track progress:

```
- [ ] Step 1: Fetch Jira ticket (MOB + linked issues)
- [ ] Step 2: Ensure repos are available locally
- [ ] Step 3: Search codebases for relevant features
- [ ] Step 4: Map mobile changes (iOS + Android)
- [ ] Step 5: Map backend changes (CHAI / Carenode)
- [ ] Step 6: Identify params, endpoints, blockers
- [ ] Step 7: Produce structured output
```

### Step 1: Fetch Jira ticket

Use Atlassian MCP (`getJiraIssue`) with `cloudId: cipherhealth.atlassian.net`.

Fetch:
- Summary, description, acceptance criteria, attachments
- Parent epic (usually under MOB-230 for ambient listening)
- **Linked issues** — especially `CIP-*` (CHAI/banff) clones
- Labels (`cursor-banff`, etc.)

If ticket summary is `[iOS]`, Android may be out of scope unless a sibling MOB ticket exists.

### Step 2: Ensure repos are available

Prefer existing local clones. If missing, shallow-clone to `/tmp/mob-analysis-repos/`:

```bash
mkdir -p /tmp/mob-analysis-repos && cd /tmp/mob-analysis-repos
for repo in banff iOrchid AndroidOrchid; do
  [ -d "$repo" ] || gh repo clone "SolarCS/$repo" "$repo" -- --depth=1
done
```

Verify access: `gh repo view SolarCS/banff`

### Step 3: Search codebases

Extract keywords from the Jira ticket (feature names, UI labels, API terms). Search all three repos.

**iOrchid starting points:**
- `Orchid/Controller/Answer/View/` — ambient listening UI (`AudioRecordingBar.swift`, `AudioRecordingViewModel.swift`)
- `Orchid/Network/` — API calls (`OrchidHttpSessionManager.m`, `ResponseModel/`)
- `Orchid/Data/Realm/` — local persistence
- `Orchid/SwiftUI/Helper/K.swift` — strings and accessibility IDs
- `UITests/AmbientListeningTests.swift` — UI test patterns

**AndroidOrchid starting points:**
- `app/src/main/java/cipherhealth/com/orchid/screens/`
- `app/src/main/java/cipherhealth/com/orchid/api/`
- Note: many MOB tickets are iOS-only; confirm Android has the feature before listing Android files

**banff (CHAI) starting points:**
- `app/controllers/api/orchid/` — mobile API endpoints
- `app/serializers/rounding/` — script/settings serializers (mobile params)
- `app/models/care_provider.rb` — CP-level config fields
- `app/services/interaction_parameters.rb` — permitted request params
- `swagger/cipher_rounds/` — API contract
- `app/javascript/evolve/components/Orchid/` — web parity (RoundingBanner.vue)
- `spec/requests/api/cipher_rounds/` — existing API behavior

Search patterns: feature name, UI button text, snake_case API fields, camelCase Swift properties.

### Step 4: Determine mobile scope

For each platform, answer:
1. Does the feature exist today? (grep for related code)
2. What files need changes?
3. Can mobile start without backend? (see Step 6)
4. What tests need updates?

**iOS-only tickets:** If summary says `[iOS]` and Android has no matching code, state Android is out of scope and note a future Android ticket may be needed.

### Step 5: Determine backend scope

**CHAI (banff)** owns:
- New API request/response params
- CP configuration fields and Provider Settings UI
- Interaction/draft persistence and validation
- Upload/submit gates (412 errors, permission checks)
- Swagger and API docs
- Linked `CIP-*` Jira tickets

**Carenode** — investigate separately if:
- Ticket mentions Carenode, transcription, LLM, or non-banff services
- Feature touches external microservices not found in banff
- Search banff first; if logic delegates to another service, call it out

For each backend need, specify:
- **READ params** (mobile consumes from API responses)
- **WRITE params** (mobile sends on draft create/update/submit)
- **Behavior changes** (validation rules, side effects like patient flags)
- **Endpoint paths** (exact routes from banff controllers)

Check whether backend work already exists: grep banff for proposed param names. If absent and linked CIP ticket is Backlog → backend is a **blocker**.

### Step 6: Blocker analysis

Produce a table:

| Work item | Can mobile start? | Blocked by backend? |
|-----------|-------------------|---------------------|
| UI / local state | Usually yes | No |
| Read config from API | Partially | Yes if param missing |
| Send data to backend | Partially | Yes if param missing |
| Upload / submit E2E | No | Yes if validation not updated |
| Integration tests | No | Yes until backend in staging |

State clearly: **"Mobile can start ~X% in parallel; cannot ship until [specific CHAI deliverables]."**

### Step 7: Produce output

Use the template in [output-template.md](output-template.md). Always include:

1. **Ticket summary** — user story in one sentence
2. **Current state** — what exists in code today (cite file paths)
3. **iOS work** — specific files and changes
4. **Android work** — same, or "out of scope" with reason
5. **CHAI / banff work** — params, endpoints, models, specs
6. **Carenode work** — only if applicable
7. **API contract table** — READ and WRITE params with types and endpoints
8. **Dependencies & sequencing** — which tickets block which
9. **Copy-paste request for CHAI** — concise param list backend can implement
10. **Test plan** — acceptance-criteria mapped to test cases
11. **Open questions** — unresolved naming, reporting, web parity

## Backend param documentation format

When mobile needs backend support, always document params this way:

### READ param (config)

```
Param:     ambient_listening_example_enabled
Type:      boolean
Default:   false (omit when not applicable)
Endpoint:  GET /care_providers/{cp_id}/scripts[/{script_id}]
When:      Only when ambient_listening_enabled is true
Purpose:   Controls whether mobile shows optional UI
```

### WRITE param (reporting / state)

```
Param:     recording_example_flag
Type:      boolean
Default:   false / null
Endpoints: POST/PUT .../interactions/drafts, POST .../create_rounding
Purpose:   Persist user choice for reporting
Send when: User selects [specific action]
Do NOT:    [conflicts with existing params]
```

### Backend behavior (not a param, but required)

```
Upload allowed when: recording_verbal_consent == true OR recording_example_flag == true
Side effect: do NOT set ambient_listening_declined_to_record when recording_example_flag == true
```

## Common ambient listening context

See [reference.md](reference.md) for established patterns (consent modal, existing params, upload flow).

## Rules

- **Investigate yourself** — clone repos, grep code, fetch Jira; do not guess file paths
- **Cite code** — use `startLine:endLine:filepath` when referencing existing implementation
- **Distinguish CHAI vs Carenode** — banff = CHAI unless ticket says otherwise
- **Be honest about blockers** — if backend param does not exist in banff main, say so
- **Propose param names** when CHAI has not defined them, but label as "proposed — confirm with CHAI"
- Do not edit Jira unless the user asks

## Additional resources

- Repo map and ambient listening params: [reference.md](reference.md)
- Output template: [output-template.md](output-template.md)
