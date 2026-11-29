# Architecture

## Stack
| Area | Technology | Responsibility |
|---|---|---|
| Language | Kotlin | Application logic |
| UI | Jetpack Compose | Screens, interaction |
| Editing/export | AndroidX Media3 Transformer | Transformations, export |
| Playback | Media3 ExoPlayer | Preview |
| Database | Room | Project and clip metadata |
| File access | Storage Access Framework | User-selected source/destination files |
| Background | WorkManager and/or appropriate foreground execution | Deferrable and user-visible long-running work |
| Optional vision | ML Kit Text Recognition | OCR only; NOT speech transcription |
| Optional AI | Pluggable adapters | External or on-device processing after evaluation |

Do not choose library versions by guess; check current stable releases, AGP requirements, and official Media3 setup guidance.

## Android compatibility
Design target API 23+ (Media3 Transformer's documented minimum). No guarantee that every codec, resolution, frame rate, or export configuration works on every device. Check device codec capabilities and test representative hardware.

## Layers
```
Compose UI -> ViewModels / UI State -> Application Services
  -> Media Engine (ExoPlayer preview, Transformer editing/export)
  -> Analysis Engine, optional (audio measurements, candidate segments, optional speech adapter)
  -> Storage Engine (Room, SAF URIs, export files)
```
- UI: projects, previews, timeline, candidate segments, settings, export progress, errors
- ViewModel: screen state, coordinates use cases; never encodes video on the main thread
- Media Engine: preview, trim, crop, transform, overlay, export
- Analysis Engine: audio measurement or optional models; never equate a heuristic score with probability of virality
- Storage Engine: project metadata and user-granted file references

## State model
```
EMPTY -> IMPORTING -> READY -> ANALYZING (optional) -> REVIEWING -> EXPORTING -> COMPLETED
EXPORTING -> FAILED
EXPORTING -> CANCELLED
```
Define and validate allowed transitions. A failed or cancelled export must never be marked completed.

## Background work and storage
- Never encode on the main thread
- Choose execution by whether work is deferrable or explicitly user-initiated and long-running
- Check current foreground-service rules, including media-processing service types and time limits; do not promise unlimited background export
- Persist export state; provide cancellation
- Use temporary output files; clean abandoned temp files safely
- Check storage availability before export where possible
- Never delete original footage during cleanup
- Use Android-supported storage APIs; no assumed access to arbitrary folders
- Keep project metadata separate from rendered media

## Error handling
| Condition | Required behavior |
|---|---|
| Invalid media | Reject import with a clear explanation |
| Unsupported codec | Explain compatibility issue; do not claim export support |
| No audio track | Disable audio-dependent analysis |
| Invalid timestamps | Reject edit before export |
| Storage full | Stop safely and report failure |
| Export failure | Mark failed, preserve project, report useful details |
| URI permission revoked | Ask user to reselect or restore access |
| Analysis failure | Offer manual editing instead |
| User cancellation | Stop processing, clean temporary output safely |
