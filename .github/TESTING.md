# Testing

Record exact commands and results after each milestone. Do not claim performance targets without measured evidence.

## Functional
- Import valid MP4; reject invalid media
- Preview source and selected clip
- Export a 20-second segment from a longer source
- Apply vertical crop and verify output
- Import and render subtitles
- Add a text overlay
- Cancel export and restart the app
- Reopen a saved project

## Boundary and failure
- Zero-length clip
- End timestamp beyond source duration
- Start greater than end
- Video without audio
- Very short video and large source video
- Low-storage condition
- Revoked file URI permission
- Unsupported or unavailable codec

## Performance (on real devices)
Export duration, peak memory where measurable, output size, thermal behavior, export failures, battery use.

## Export output validation
File exists, non-zero size, readable metadata, video track present, duration within tolerance, plays back.

## Milestone acceptance
See DEVELOPMENT_ROADMAP.md. Test on representative hardware; do not claim compatibility with every device.
