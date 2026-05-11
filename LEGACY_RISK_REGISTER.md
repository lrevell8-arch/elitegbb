# LEGACY RISK REGISTER

This register tracks the critical risks identified during the Phase 3 audit of `lrevell8-arch/elitegbb` that must be mitigated during migration to `hoop-master-platform-v2`.

## 1. Auth Risk
- **Description**: The legacy repository uses custom Python JWT authentication (`backend/auth.py`) alongside an emergent Supabase Auth implementation.
- **Risk Level**: High
- **Migration Complexity**: High
- **Recommended Mitigation**: Completely deprecate the custom Python JWT logic. The target monorepo must rely 100% on Supabase Auth via the `packages/features/src/crm/contexts/AuthContext.tsx` provider.

## 2. Secrets Exposure Risk
- **Description**: Legacy `.sh` scripts, undocumented test scripts, and monolithic `server.py` may contain hardcoded bypasses or outdated API keys.
- **Risk Level**: High
- **Migration Complexity**: Medium
- **Recommended Mitigation**: Do not blindly copy-paste Python or Bash scripts. Audit all environment variables (`.env`, `wrangler.toml`) and ensure they map securely to the target's `.env.example`.

## 3. Minor/Player Privacy Risk
- **Description**: `IntakeForm.js` and `PlayerEvaluation.js` handle sensitive PII for minors (DOB, parent contact, analytics).
- **Risk Level**: Critical
- **Migration Complexity**: High
- **Recommended Mitigation**: Apply strict Supabase Row Level Security (RLS) policies in the target monorepo. Ensure only the authenticated parent/player or verified admin can access these specific rows. Ensure no public APIs expose player directories inadvertently.

## 4. Payment Risk
- **Description**: Stripe integration is tightly coupled inside `backend/server.py` with hardcoded tier IDs (`price_basic_monthly`, `price_premium_monthly`).
- **Risk Level**: High
- **Migration Complexity**: High
- **Recommended Mitigation**: Rewrite Stripe webhook handlers as isolated Supabase Edge Functions or Next.js/Vite server routes. Move hardcoded product IDs to a configuration matrix or database table.

## 5. Deployment Risk
- **Description**: Fragmented targets (Netlify, Cloudflare Pages, Vercel) with conflicting config files (`firebase.json`, `netlify.toml`, `wrangler.toml`).
- **Risk Level**: Medium
- **Migration Complexity**: Low
- **Recommended Mitigation**: Discard all legacy deployment files. Use the target monorepo's Turborepo configuration to orchestrate standard Vite builds for all apps.

## 6. Supabase / Data Migration Risk
- **Description**: Legacy schemas are scattered (`community_schema.sql`, `supabase_schema.sql`, `fix_columns.sql`) leading to potential data collisions or missing indexes.
- **Risk Level**: High
- **Migration Complexity**: High
- **Recommended Mitigation**: Consolidate the entire legacy database schema into a single clean `init.sql` or sequential migration chain within `packages/supabase/migrations/` in the target monorepo.

## 7. Stale Dependency Risk
- **Description**: Legacy CRA frontend and Python backend use outdated package versions (`package-lock.json`, `requirements.txt`).
- **Risk Level**: Medium
- **Migration Complexity**: Medium
- **Recommended Mitigation**: Do not migrate legacy `package.json` files. Re-install required dependencies fresh in the target monorepo workspaces.
