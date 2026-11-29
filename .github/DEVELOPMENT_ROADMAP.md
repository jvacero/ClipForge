# Development Roadmap

Implement one milestone at a time. Do not proceed while the current milestone has unresolved build-breaking errors. Record known limitations rather than hiding them.

| # | Milestone | Scope | Acceptance criteria |
|---|---|---|---|
| 1 | Foundation | Project setup, Compose navigation, file picker, preview, Room | Import a local video, preview it, save project metadata |
| 2 | Basic editor | Manual trim, crop, vertical formatting, text overlays, export | Export a selected segment and play the result |
| 3 | Subtitles | SRT import, manual editor, caption rendering | Export captions at the intended timestamps |
| 4 | Audio suggestions | Audio analysis, candidate timestamps, merging, review UI | Measured candidates; user can accept/reject |
| 5 | Optional AI | Evaluate and integrate speech recognition or other adapters | Each feature has a tested contract, resource profile, and offline/online classification |
| 6 | Optimization | Cancellation, memory, storage, capability checks, benchmarks | Repeated export tests without corrupted output or uncontrolled storage growth |

## Per-milestone checklist
1. Inspect repo, report state
2. Short plan for this milestone only
3. Implement
4. Compile and run tests; report exact commands and results
5. Update README status table (implemented / incomplete / limitations / next steps)
