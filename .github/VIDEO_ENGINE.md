# Video Engine

## Import and validation
Use the Storage Access Framework / system document picker; request access to the user-selected file rather than assuming broad storage access.

First test matrix prioritizes MP4 with H.264/AVC video and AAC audio. This is a prioritization, not a statement of exhaustive support. A `.mp4` extension does not guarantee a valid, decodable file.

Flow: select file -> validate URI access -> read metadata and tracks -> validate duration and dimensions -> create project record -> generate thumbnail -> show preview.

Checks: URI can be opened; a video track exists; duration and dimensions readable; audio presence recorded (not assumed); device codec support checked where relevant; invalid/unsupported media gets a useful error.

## Manual editing (MVP)
Set start/end timestamps; preview the selected range; choose a 9:16 profile; choose center crop, blurred background, or manual positioning; add text overlays and imported subtitles; adjust supported audio settings; review the composition before export.

| Mode | Behavior |
|---|---|
| Center crop | Crop to fill the vertical frame; user must preview |
| Blurred background | Background treatment with original frame in foreground, only if achievable with supported Media3 effects (verify) |
| Manual positioning | User adjusts crop/framing position |

Do not assume important action or speaker is centered. Preserve user control over framing.

## Export (Media3 Transformer)
Conceptual clipping configuration only, not a runnable export:
```kotlin
val clippingConfiguration =
    MediaItem.ClippingConfiguration.Builder()
        .setStartPositionMs(startMs)
        .setEndPositionMs(endMs)
        .build()
val mediaItem = MediaItem.Builder()
    .setUri(sourceUri)
    .setClippingConfiguration(clippingConfiguration)
    .build()
val editedMediaItem = EditedMediaItem.Builder(mediaItem).build()
```
The full implementation must configure Transformer, output destination, listener callbacks, effects, cancellation, and error handling using the API of the selected Media3 version.

Suggested output profile (targets, not guarantees): 9:16, 1080x1920, MP4, H.264/AVC and AAC where supported, source-compatible or user-selected supported frame rate.

Validate output: file exists, non-zero size, readable metadata, video track present, duration within tolerance, successful playback.

## Subtitles
MVP: manual creation/editing, SRT import, timestamp validation, caption styling and positioning, rendering during export.

SRT example:
```
1
00:00:01,000 --> 00:00:03,500
Welcome to the server!

2
00:00:03,500 --> 00:00:06,000
Let's see what happens!
```

## Speech recognition (Phase 2+, separate capability)
ML Kit Text Recognition reads text in images; it is NOT speech-to-text. Pick an engine only after evaluating Android integration, language support, Filipino/English accuracy, offline support, model size, memory, licensing, and processing time.
```kotlin
interface SpeechRecognitionEngine {
    suspend fun transcribe(audioUri: Uri, language: String?): List<TranscriptSegment>
}
data class TranscriptSegment(val startMs: Long, val endMs: Long, val text: String)
```
Validate `startMs >= 0`, `endMs > startMs`, non-blank text. Define deliberate behavior for overlapping segments.

## Audio-based highlight suggestions (Phase 2)
Pipeline: imported media -> access/extract audio via a verified implementation -> measure windows -> identify candidate changes -> build bounded segments -> merge overlaps -> show list for human review.

```
Window: 500 ms (configurable test value)
RMS  = sqrt(sum(sample^2) / N)
dBFS = 20 * log10(RMS), only when RMS > 0   // handle zero RMS separately
```
Do not invent a Media3 API for audio extraction; select and verify the decoding method.

Candidate boundaries:
```
candidateStart = eventTime - preRoll   (clamp >= 0)
candidateEnd   = eventTime + postRoll  (clamp <= source duration)
require end > start; apply configurable min/max duration; merge overlaps where appropriate
```
Illustration only: event at 240 s, 8 s pre-roll, 12 s post-roll -> 232 to 252 s. Defaults for testing, not validated optimal values.

Loudness cannot reliably identify jokes, story context, visual surprises, sarcasm, or interesting gameplay decisions. Candidates are never labeled verified highlights; manual review required.
