# CLAUDE.md — ClipForge Android

Native Android short-form video editor (Kotlin, Jetpack Compose, AndroidX Media3 Transformer).
This file is the standing instruction set for Claude Code. Detailed requirements live in `docs/`.

## Read first
- `docs/PRD.md` — scope, priorities, out-of-scope items
- `docs/ARCHITECTURE.md` — layers, state model, background work
- `docs/VIDEO_ENGINE.md` — import validation, formatting, export, analysis
- `docs/DATABASE.md` — Room schema
- `docs/TESTING.md` — test matrix and acceptance checks
- `docs/DEVELOPMENT_ROADMAP.md` — milestones (work on ONE at a time)
- `docs/UI_SPECIFICATION.md` — UI responsibilities (stub; expand with the user)

## Accuracy rules
- Do not hallucinate APIs, classes, methods, dependency versions, or platform capabilities. Verify uncertain details against official documentation before using them.
- Do not select library versions by guess. Check current stable releases, compatibility, Android Gradle Plugin requirements, and the official Media3 setup guide.
- Do not claim a feature works unless its implementation exists and has been tested.
- If a requirement cannot be implemented as written, explain the limitation and propose the smallest technically valid alternative.
- Do not silently replace failed operations, alter source footage, or mark failed exports as successful.
- Do not invent a Media3 API for audio extraction. Select and verify a method first.

## Product rules
- No paid services as mandatory dependencies. Optional cloud services must be clearly identified and disabled by default.
- No unauthorized video downloading, scraping, or automatic publishing.
- The MVP must be useful with no internet access and no AI services.
- Ask for explicit consent before sending media to any external AI service.
- Never hardcode secrets; store API credentials securely.
- Never delete original footage as part of cleanup.
- Never encode video on the main thread.
- Experimental features stay labeled experimental. An audio peak is a possible signal, not a verified highlight.

## Working method
1. Inspect the repository first and report its current state. Do not overwrite existing work without understanding it.
2. Write a short plan for the current milestone only.
3. Implement one milestone at a time. Never generate the whole app in one step.
4. After each milestone: compile, run relevant tests, and report exact commands and results.
5. Maintain a list of implemented features, incomplete features, known limitations, and next steps (in README.md).
6. Ask for clarification only when a missing decision blocks implementation; otherwise choose a conservative documented default and record it.
7. Do not start the next milestone while the current one has unresolved build-breaking errors.
8. Produce a debug APK when the build environment supports it.

## Deliverables
Complete Android Studio project, source, Gradle config, tests, README, build instructions, known-limitations list.

## Conventions
- Package areas under `app/src/main/java/.../`: `ui/`, `data/`, `media/`, `analysis/`, `export/`, `services/`. Names may change if you explain why and keep responsibilities separated.
- Target API 23+ (Media3 Transformer minimum per its docs). This does not guarantee codec/resolution support on every device; check device capabilities.
