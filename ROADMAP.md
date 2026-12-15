# Future Feature Roadmap — SubLingo AI

## Phase 1 (Delivered in v1.0)
- Local-first MP4/WebM/MOV/MP3/WAV/M4A media validation & preview
- Browser Whisper speech transcription (WebGPU + WASM fallback in Web Worker)
- SRT & VTT parsing, validation, overlap repair, and SRT/VTT/TXT export
- Bilingual subtitle editor with timeline, Undo/Redo, Search & Replace, and live player styling
- Modular translation adapter (Worker Proxy, OpenAI-compatible BYOK, LibreTranslate BYOK)
- Supabase Auth, PostgreSQL schema, Row Level Security, and Local Demo Mode

## Phase 2 (Collaboration & Media Workflows)
- **Team Workspaces & Shared Projects:** Multi-user review comments and role permissions (`viewer`, `editor`, `reviewer`) for Business tier.
- **Speaker Diarization Enhancement:** Automatic multi-speaker segmentation and color-coded speaker tracks on the timeline.
- **Subtitle Quality Linter:** Real-time CPS (characters-per-second) and line-length readability checks per target language.
- **Multi-Language Batch Export:** Export ZIP bundles containing all target languages in SRT + VTT simultaneously.

## Phase 3 (Payments & Enterprise Extensions)
- **Modular Regional Billing Adapters:** Plug in Stripe, Paddle, LemonSqueezy, or local payment gateways into the `billing_intents` and `profiles.plan_tier` webhook pipeline.
- **Cloudflare R2 Presigned Storage (Opt-In):** Optional encrypted media persistence for teams editing large videos across multiple devices.
- **Waveform Audio Visualization:** Web Audio peak rendering on the timeline scrubber for frame-accurate cue alignment.
