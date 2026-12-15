# SubLingo AI

> **"Understand Every Video. Speak Every Language."**

SubLingo AI is a privacy-first, multilingual subtitle transcription, translation, editing, and video preview SaaS built with React, Vite, TypeScript, Tailwind CSS, Supabase (PostgreSQL + Auth + RLS), and Cloudflare Pages / Workers.

---

## Key Capabilities

- **Local-First Video & Audio Processing:** Drag and drop MP4, WebM, MOV (browser-dependent), MP3, WAV, or M4A files with validation, size warnings, read progress, and cancellation—no unnecessary media uploads to a backend database.
- **On-Device AI Speech Transcription:** Lazy-loaded Whisper models via `@huggingface/transformers` inside a background Web Worker with WebGPU acceleration and WebAssembly CPU fallback, estimated model size disclosure, progress bars, cancellation, and SRT/VTT import fallback.
- **Multilingual Translation & Glossaries:** Modular provider adapter architecture supporting Cloudflare Worker proxies, optional Bring Your Own Key (BYOK) HTTPS endpoints (OpenAI-compatible & LibreTranslate), 55+ languages, speaker-label preservation, glossary term enforcement, and full manual editing.
- **Professional Dual-Column Subtitle Editor:** Synchronized HTML5 video/audio player, interactive timeline scrubber, dual Original/Translated columns, start/end timestamp validation, overlap repair, add/delete/split/merge/duplicate cues, Undo/Redo (`Ctrl/Cmd+Z`, `Ctrl/Cmd+Y`), Search & Replace, and auto-save.
- **Real Subtitle Exports:** Export validated `.srt`, `.vtt`, and `.txt` files in Original, Translated, or Bilingual formats, plus optional experimental FFmpeg.wasm video subtitle burn-in.
- **Local Demo Mode & Cloud Sync:** Evaluable immediately without any API keys or Supabase setup via clearly labelled Local Demo Mode (`localStorage`), or backed by Supabase Auth & PostgreSQL Row Level Security.

---

## Quick Start (Local Development)

### 1. Prerequisites
- Node.js 20+ and npm

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables (Optional for Local Demo Mode)
```bash
cp .env.example .env.local
```
Leave `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` blank to run in **Local Demo Mode**, or populate them with your Supabase project values for cloud authentication and persistence.

### 4. Start Development Server
```bash
npm run dev
```

### 5. Run Typecheck, Tests, and Production Build
```bash
npm run lint
npm test
npm run build
```

---

## Project Structure

```text
sublingo-ai/
├── public/                     # Static assets, SEO robots.txt, sitemap.xml, Cloudflare _headers/_redirects
├── src/
│   ├── components/
│   │   ├── common/             # SEO metadata component
│   │   ├── editor/             # VideoSubtitlePlayer, SubtitleTimeline, SubtitleEditorWorkspace
│   │   ├── layout/             # Responsive Navbar & Footer
│   │   └── media/              # Drag-and-drop MediaDropzone with validation & cancel
│   ├── contexts/               # AuthContext (Supabase + Demo fallback), SettingsContext (BYOK memory/session)
│   ├── lib/
│   │   ├── ffmpeg/             # Optional lazy-loaded FFmpeg.wasm video burn-in
│   │   ├── media/              # File validation & Web Audio 16kHz mono extraction
│   │   ├── storage/            # Unified LocalStorage & Supabase repository
│   │   ├── subtitles/          # SRT/VTT parsers, validator, exporter, demo sample data
│   │   ├── supabase/           # Supabase client initialization
│   │   ├── transcription/      # Hardware check & Whisper Web Worker
│   │   └── translation/        # Translation adapters, rate limiter, glossary post-check
│   ├── pages/                  # Landing, Demo, Dashboard, Editor, Auth, Settings, Pricing, Admin, Help, Features, Legal
│   └── test/                   # Vitest + React Testing Library test suite
├── supabase/
│   ├── schema.sql              # PostgreSQL tables, triggers, RLS policies, data deletion RPC
│   └── seed_admin.sql          # SQL script to promote an admin user
└── workers/
    └── api/                    # Cloudflare Worker API (/api/health, /api/translate, /api/admin/*)
```

---

## Security Guarantees

- **Row Level Security (RLS):** Every table in `supabase/schema.sql` restricts reads/writes strictly to `auth.uid() = user_id`.
- **Privilege Escalation Prevention:** Database trigger `prevent_profile_privilege_escalation` prevents authenticated users from modifying their own `role` or `plan_tier`.
- **Zero Secret Storage for BYOK:** Optional user API keys are held only in browser memory (or opt-in `sessionStorage`) and are never written to PostgreSQL or logged.
- **Server-Side Admin Authorization:** `/api/admin/*` endpoints verify the user's Supabase JWT and `profiles.role === 'admin'` on the Cloudflare Worker using `SUPABASE_SERVICE_ROLE_KEY`.

---

## Related Documentation

- [Deployment Guide](./DEPLOYMENT.md)
- [Admin Setup Instructions](./ADMIN_SETUP.md)
- [Future Feature Roadmap](./ROADMAP.md)
