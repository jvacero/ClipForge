# ClipForge Android

A proposed native Android short-form video editor: import local footage, trim segments, format to vertical 9:16, add captions/text overlays, and export MP4. Automation for authorized gaming footage comes in later phases.

> **Status: Milestone 1 (Foundation) code written but NOT yet compiled or tested.**
> It was written in an environment with no network access and no Android SDK, so nothing has been built, run, or unit-tested. Treat it as a first draft for `./gradlew` to judge.

## Stack
Kotlin · Jetpack Compose · Media3 ExoPlayer (preview) · Media3 Transformer (export, Milestone 2) · Room · Storage Access Framework.

## First steps on your machine
1. Open this folder in Android Studio (JDK 17, Android SDK 36). Let it sync.
2. Generate the Gradle wrapper if it is missing: `gradle wrapper --gradle-version 8.13` (only `gradle-wrapper.properties` is included; no `gradlew` or wrapper jar).
3. Build and test (exact commands to report back):
   - `./gradlew testDebugUnitTest`
   - `./gradlew assembleDebug`
4. Fix whatever breaks (see "Dependency versions" below first), commit the generated `app/schemas/` JSON, then install on a device and try an import.

## Dependency versions (checked 2026-11-30)
| Dependency | Version | Status |
|---|---|---|
| AndroidX Media3 | 1.11.1 | Verified: stable channel, released 2026-09-10 |
| Room (2.x, `androidx.room`) | 2.8.5 | Verified. Room 3.x (`androidx.room3`) exists but is a breaking change; not used |
| KSP | 2.3.12 | Verified; requires AGP 8.12+ |
| Compose BOM | 2026.08.00 | Seen in official docs; not confirmed newest |
| Android Gradle Plugin | 8.13.2 | Seen in official docs; not confirmed newest. AGP 9.x exists and is not used |
| Gradle | 8.13 | From memory; confirm against the AGP compatibility table |
| Kotlin, activity-compose, lifecycle, core-ktx, coroutines, JUnit | see `gradle/libs.versions.toml` | **Not verified**; versions believed to exist, from memory |

## Milestone 1 status
| Item | Status |
|---|---|
| Implemented (unbuilt) | Project/Gradle setup; SAF video picker; import validation (video track, duration, dimensions, audio presence recorded, decoder lookup); thumbnail; Room DB (projects, clips, subtitles tables; DAOs); project list; ExoPlayer preview; project state model with transition validation |
| Unit tests written (unrun) | `MediaValidatorTest`, `ProjectStateTest`, `DurationFormatTest` |
| Not implemented | Trim, crop/format, captions, export (Milestones 2-3), audio analysis, AI |
| Not tested | Everything on a device; Room DAO/instrumented tests do not exist yet |

## Decisions and known limitations
- **Navigation:** simple state-based list/preview switching; `navigation-compose` was not added because its version could not be verified. Add it when screens grow.
- **Metadata:** uses framework `MediaExtractor` / `MediaMetadataRetriever` rather than Media3's metadata APIs (Media3 1.11 deprecates `androidx.media3.exoplayer.MetadataRetriever` in favor of `androidx.media3.inspector.MetadataRetriever`; verify before switching).
- **Revoked URI access:** detected and shown in the list and preview, but the **relink workflow is not implemented**.
- **Decoder check:** uses `MediaCodecList`; if it can't determine support, import is allowed rather than blocked.
- **Persistent access:** if Android won't grant a persistable URI permission, import still succeeds but shows a notice.
- **Thumbnail:** best-effort; a failure does not fail the import.
- **Not covered:** no launcher icon, no delete-project UI, no release signing, no instrumented tests.

## Next steps
1. Build, fix compile errors, run unit tests, record results here.
2. Manual device test of import and preview with a valid H.264/AAC MP4, a video without audio, and a non-video file.
3. Then Milestone 2 (add `media3-transformer` and `media3-effect`, verified against the Transformer getting-started guide).

## References
- Media3 Transformer: https://developer.android.com/media/media3/transformer
- Android editing app guide: https://developer.android.com/media/implement/editing-app
- Supported formats: https://developer.android.com/media/media3/transformer/supported-formats
- Getting started: https://developer.android.com/media/media3/transformer/getting-started
- Storage Access Framework: https://developer.android.com/guide/topics/providers/document-provider
- WorkManager long-running tasks: https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/long-running
- Foreground service types: https://developer.android.com/develop/background-work/services/fgs/service-types
