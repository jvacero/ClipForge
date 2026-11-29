# Database (Room)

Proposed schema. These are app-defined structures, not library types. Do not store video binaries in Room; store metadata and references only. Handle revoked URI permissions and provide a relink workflow.

```kotlin
@Entity(tableName = "projects")
data class ProjectEntity(
    @PrimaryKey val id: String,
    val name: String,
    val sourceUri: String,
    val sourceDurationMs: Long,
    val createdAt: Long,
    val updatedAt: Long
)

@Entity(tableName = "clips")
data class ClipEntity(
    @PrimaryKey val id: String,
    val projectId: String,
    val startMs: Long,
    val endMs: Long,
    val outputUri: String?,
    val status: String
)

@Entity(tableName = "subtitles")
data class SubtitleEntity(
    @PrimaryKey val id: String,
    val clipId: String,
    val startMs: Long,
    val endMs: Long,
    val text: String
)
```

## Notes for implementation
- Add foreign keys / indices and migrations deliberately; the proposal above omits them.
- `ClipEntity.status` should map to the export state model in ARCHITECTURE.md; consider an enum with a type converter.
- Persist export state so a restart after cancel/failure shows the correct status.
- Validate on write: `startMs >= 0`, `endMs > startMs`, `endMs <= sourceDurationMs`.

## Implemented in Milestone 1 (deviations from the proposal)
- `ProjectEntity` gained `widthPx`, `heightPx`, `hasAudio`, `videoMimeType`, `thumbnailPath` (the spec requires dimensions and audio presence to be recorded).
- `ClipEntity` -> `ProjectEntity` and `SubtitleEntity` -> `ClipEntity` have foreign keys with `CASCADE` delete and indices. Deleting a project row removes metadata only, never source footage.
- Database version 1, `exportSchema = true`, schema JSON written to `app/schemas/` via the KSP arg `room.schemaLocation`. Commit those files once generated.
- Room 2.8.x (`androidx.room`) is used, not Room 3.x (`androidx.room3`, a different package with breaking changes).
