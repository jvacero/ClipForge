# UI Specification (stub)

The source spec defines UI responsibilities but no screen designs. Expand this file with the user before building screens beyond Milestone 1 basics.

## Responsibilities (from the spec)
Display projects, previews, timeline, candidate segments, settings, export progress, and errors. ViewModels hold screen state; no video encoding on the main thread.

## Screens implied by the milestones (proposal, to be confirmed)
- Project list / import (document picker)
- Preview + trim (start/end controls, selected-range preview)
- Format (9:16 mode: center crop, blurred background, manual positioning)
- Captions and text overlays (SRT import, manual editor, styling/position)
- Review + export (progress, cancel, success/failure, playback of result)
- Candidate review (Phase 2): accept/reject suggested segments, labeled as suggestions
- Settings: optional cloud/AI features, disabled by default, with explicit consent

## Required UI behaviors
- Show useful, specific error messages per the error table in ARCHITECTURE.md
- Offer relink when a URI permission is revoked
- Never display a failed or cancelled export as completed
- Label experimental features as experimental
