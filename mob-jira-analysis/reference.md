# MOB Jira Analysis — Reference

## Repository map

### SolarCS/iOrchid (iOS)

| Area | Path |
|------|------|
| Consent modal UI | `Orchid/Controller/Answer/View/AudioRecordingBar.swift` |
| Consent logic | `Orchid/Controller/Answer/View/AudioRecordingViewModel.swift` |
| Delegate / sync | `Orchid/Controller/Interaction/InteractionTableViewController+Extensions.swift` |
| API body builder | `Orchid/Network/OrchidHttpSessionManager.m` (~`createInteractionPostBody`) |
| Draft/recording API | `Orchid/Network/OrchidHttpSessionManager+Interaction.swift` |
| Script response model | `Orchid/Network/ResponseModel/ResponseScript.swift` |
| User settings | `Orchid/Network/ResponseModel/ResponseOrchidSettings.swift` |
| Patient list flags | `Orchid/Network/ResponseModel/ResponseRoundablePatients.swift` |
| Local interaction | `Orchid/Data/Realm/RealmInteraction.h/.m` |
| Local script | `Orchid/Data/Realm/RealmScript.h/.m` |
| Strings / a11y | `Orchid/SwiftUI/Helper/K.swift` |
| UI tests | `UITests/AmbientListeningTests.swift`, `UITests/UITestHelper/CHAudioRecordable.swift` |

### SolarCS/AndroidOrchid (Android)

| Area | Path |
|------|------|
| Screens | `app/src/main/java/cipherhealth/com/orchid/screens/` |
| API | `app/src/main/java/cipherhealth/com/orchid/api/OrchidService.kt` |
| Strings | `app/src/main/res/values/strings.xml` |

**Note:** Ambient listening may not exist on Android yet. Grep for `ambient`, `consent`, `recording_verbal` before assuming parity work.

### SolarCS/banff (CHAI backend)

| Area | Path |
|------|------|
| Mobile interaction drafts | `app/controllers/api/orchid/interaction_drafts_controller.rb` |
| Medical conversation upload | `app/controllers/api/orchid/medical_conversations_controller.rb` |
| Script serializer (mobile params) | `app/serializers/rounding/script_serializer.rb` |
| Interaction params | `app/services/interaction_parameters.rb` |
| CP model | `app/models/care_provider.rb` |
| CP settings UI | `app/javascript/evolve/components/ProviderSettings/CareProviderSettings.vue` |
| Web rounding consent | `app/javascript/evolve/components/Orchid/RoundingBanner.vue` |
| Web rounds API | `app/controllers/vue/rounds_controller.rb` |
| Swagger | `swagger/cipher_rounds/v9/swagger.yaml`, `v10/swagger.yaml` |
| API specs | `spec/requests/api/cipher_rounds/v8/` |

## Team ownership

| Team | Owns | Jira project |
|------|------|--------------|
| **CHAI** | banff backend, Evolve web, mobile API, CP config | `CIP-*` |
| **Mobile** | iOrchid, AndroidOrchid | `MOB-*` |
| **Carenode** | External services if referenced in ticket (transcription, etc.) | varies — confirm in ticket |

MOB tickets often clone to `CIP-*` for backend work. Always check `issuelinks` on the MOB ticket.

## Existing ambient listening API params

### Mobile reads (already shipped)

| Param | Type | Endpoint | Purpose |
|-------|------|----------|---------|
| `ambient_listening_access` | boolean | `GET /user_settings` | User permission |
| `ambient_listening_enabled` | boolean | Script API | Script supports AL |
| `ambient_listening_consent_suggested_script` | string (optional) | Script API | CP consent verbiage |
| `ambient_listening_declined_to_record` | boolean | Admitted patients API | Patient previously declined |

### Mobile writes (already shipped)

| Param | Type | Endpoints | Values |
|-------|------|-----------|--------|
| `recording_verbal_consent` | boolean \| null | Draft POST/PUT, `create_rounding` | true = given, false = declined, null = unanswered |

### Upload flow (mobile)

1. User consents → draft create/update with `recording_verbal_consent`
2. `POST .../drafts/{id}/upload_recording_started`
3. `POST .../drafts/{id}/upload_recording` (multipart audio)
4. Poll `GET .../drafts/{id}/medical_conversation_status`
5. Submit round via `create_rounding`

**Upload gate today:** `recording_verbal_consent` must be truthy or backend returns 412.

## Consent modal flow (iOS today)

1. User taps **Start** → consent modal opens
2. **Consent Given** → `recording_verbal_consent: true`, recording starts
3. **Declined** → `recording_verbal_consent: false`, no recording, patient flagged declined

Files: `AudioRecordingBar.swift`, `AudioRecordingViewModel.handleConsentGranted`, delegate in `InteractionTableViewController+Extensions.swift`.

## How to check if backend work is done

```bash
cd /path/to/banff
rg "your_proposed_param_name" app/ swagger/ spec/
```

No matches + linked CIP ticket in Backlog = **not done, mobile blocked for E2E**.

## Related MOB epic

Ambient listening GA work typically rolls up to **MOB-230**. Check sibling tickets (MOB-261 consent verbiage, MOB-258 location rounding, etc.) for conflicts on same files.
