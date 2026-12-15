# Deployment Guide — SubLingo AI

This guide covers deploying SubLingo AI using **Supabase (Free Tier)**, **Cloudflare Pages** (frontend), and **Cloudflare Workers** (optional API proxy & admin console).

---

## 1. Supabase Database & Auth Setup

1. Create a free project at [supabase.com](https://supabase.com).
2. Open the **SQL Editor** in your Supabase Dashboard.
3. Copy and execute the entire contents of `supabase/schema.sql`.
4. Under **Authentication → Providers → Email**, configure email confirmation and redirect URLs:
   - Site URL: `https://your-domain.pages.dev`
   - Redirect URLs: `https://your-domain.pages.dev/**` and `http://localhost:5173/**`
5. Under **Project Settings → API**, copy:
   - `Project URL` → `VITE_SUPABASE_URL`
   - `anon public` key → `VITE_SUPABASE_ANON_KEY`
   - `service_role` key → keep strictly server-side for Cloudflare Worker (`SUPABASE_SERVICE_ROLE_KEY`).

---

## 2. Frontend Deployment on Cloudflare Pages

1. Connect your repository to **Cloudflare Pages** (or deploy via Wrangler CLI).
2. Configure build settings:
   - **Framework preset:** Vite
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
3. Set Environment Variables in Cloudflare Pages:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_API_BASE_URL` (optional; URL of your deployed Worker below)
   - `VITE_APP_URL` (your production URL)
4. `public/_redirects` and `public/_headers` are automatically copied to `dist/` to enable SPA routing and security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`).

---

## 3. Cloudflare Worker Deployment (`workers/api`)

Deploy the lightweight backend API for server-side translation proxying, rate limiting, and admin endpoints:

```bash
cd workers/api
npm install
npx wrangler login

# Set server-side secrets (NEVER put these in frontend .env files)
npx wrangler secret put SUPABASE_URL
npx wrangler secret put SUPABASE_SERVICE_ROLE_KEY
npx wrangler secret put OPENAI_API_KEY          # Optional if TRANSLATION_PROVIDER=openai

# Deploy Worker
npx wrangler deploy
```

Update `wrangler.toml` `ALLOWED_ORIGINS` with your production Cloudflare Pages domain, and set `VITE_API_BASE_URL` in Cloudflare Pages to the deployed Worker URL.
