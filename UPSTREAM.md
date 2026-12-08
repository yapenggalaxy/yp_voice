# yp_voice upstream baseline

`yp_voice` starts from [VoiceInk](https://github.com/Beingpax/VoiceInk), a native macOS voice-input application. This repository is an independent derivative, not an official VoiceInk release.

- Upstream branch: `main`
- Imported commit: `495ade1528f718dccb90b8e2e455cb898ccbf6e2`
- Import date: 2026-12-08
- License: GNU GPL v3, as declared by upstream; the upstream license and attribution are retained.
- Imported as a source snapshot without upstream commit history. GitHub push protection detected historical Groq and Polar credentials in upstream commits, so those commits are excluded rather than bypassing protection. This initialization changes documentation only; application code and build configuration remain at the imported baseline.

## Development direction

- User-configurable recording shortcut, with Fn toggle mode as the intended default: press once to start, press again to finish, Esc to cancel.
- Insert the completed text into the intended input field without automatically sending the message.
- OpenAI-backed transcription and optional light text cleanup.
- Editable personal vocabulary, with reviewable and reversible learning from corrections, especially Chinese and mixed Chinese/English terminology.

These are development targets, not a claim that this baseline already meets all requirements. Validate existing behavior before changing it.

## Build and verification

Follow [BUILDING.md](BUILDING.md) for upstream build requirements and local-build instructions. The application still uses upstream names, identifiers, service endpoints, and release configuration; review these before publishing a yp_voice application build.

The import was performed on a machine with Swift 6.3.3 and Command Line Tools selected, but no usable Xcode installation was found in `/Applications`. A full app build, microphone permissions, Fn behavior, and real AI-provider calls have not been validated during initialization.

## Git remotes

- `origin`: `https://github.com/yapenggalaxy/yp_voice.git` — project development and pushes.
- `upstream`: `https://github.com/Beingpax/VoiceInk.git` — source tracking and future update comparisons.

The destination starts with its own initial commit. Upstream history and release tags are not published. Compare future upstream snapshots against the imported commit above; the two repositories do not share Git ancestry.
