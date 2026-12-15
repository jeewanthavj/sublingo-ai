# Admin Setup Instructions — SubLingo AI

SubLingo AI enforces administrator authorization **server-side** using Supabase Auth JWT verification and a database trigger preventing self-promotion.

---

## Step 1: Register a Normal Account
Sign up through the SubLingo AI web interface (`/auth?mode=register`) using your administrator email address and verify your email if confirmation is enabled.

## Step 2: Promote the Account in Supabase SQL Editor
Run `supabase/seed_admin.sql` in your Supabase SQL Editor (replacing `admin@example.com` with your account email):

```sql
UPDATE public.profiles
SET role = 'admin'
WHERE email = 'admin@example.com';
```

> **Security Note:** Authenticated browser clients cannot update `role` or `plan_tier` themselves because `trg_prevent_profile_privilege_escalation` blocks any client-side modification to those columns.

## Step 3: Configure Cloudflare Worker Secrets
Ensure the Worker (`workers/api`) has:
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`

When you visit `/admin`, the frontend sends your Supabase JWT (`Authorization: Bearer <token>`) to `/api/admin/stats` and `/api/admin/config`. The Worker validates the token with Supabase Auth and queries `profiles.role` using the service role key before returning data or allowing feature-flag updates.
