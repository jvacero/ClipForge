# Product Requirements

## Overview
Native Android app for editing short-form video. Primary workflow: import locally available footage, select segments, format vertically, add captions or text overlays, preview, export MP4. The first release prioritizes a dependable manual editor. Automated highlight detection and AI are later additions, not MVP prerequisites. Initial budget: ₱0 using free tools, subject to device and service limits.

## Objectives
- Import user-selected video files
- Read metadata and preview source footage
- Manually select and trim segments
- Create vertical 9:16 outputs with configurable crop or background treatment
- Import SRT subtitles; support manual caption editing
- Basic text overlays and audio controls
- Export and validate MP4 output
- Persist project metadata and recover after restarts
- Keep core editing available offline

## Feature priority
| Priority | Features |
|---|---|
| MVP | Import, metadata, preview, manual trim, crop/scale, vertical formatting, SRT import, manual captions, text overlays, basic audio controls, MP4 export, project persistence, error handling |
| Phase 2 | Audio silence/loudness analysis, candidate segment suggestions, automatic transcription after engine selection, batch processing, title suggestions |
| Experimental | Semantic highlight detection, funny-moment classification, visual gameplay event recognition, speaker identification, AI commentary, topic-to-video generation |

Experimental features stay clearly labeled until implemented and evaluated.

## Out of scope for MVP
- Automatic downloading from YouTube or other platforms
- Automatic publishing to social platforms
- Guaranteed viral, funny, or engaging moment detection
- Mandatory cloud AI processing
- Claims of compatibility with every Android device or media format

## Privacy, copyright, platform rules
- Process only footage the user owns or is authorized to edit
- No unauthorized downloading or scraping
- Explicit consent before sending media to an external AI service; cloud processing optional and disclosed
- No automatic publishing
- Secure credential storage; no hardcoded secrets
- Permission to clip does not automatically grant monetization rights or permission to post on every platform

## Definition of Done: first usable release
- User can select a local video
- App reads media metadata
- User can set start and end timestamps
- App can create a vertical output
- App can add basic captions
- App can export an MP4
- Exported video can be played
- Project metadata survives restarts
- Export failures are reported correctly
- No unauthorized downloading required

AI highlight detection is not required for the first usable release.
