# LEGACY TO MONOREPO MAP

| Legacy Feature | Source Paths | Target Destination | Action | Notes |
|---|---|---|---|---|
| **Intake Form** | `frontend/src/pages/IntakeForm.js` | `apps/web/src/pages/dashboard/ServiceIntakePage.tsx` | REWRITE | Migrate from huge monolith JS to modular TS hook forms. |
| **Coach Dashboard** | `frontend/src/pages/CoachDashboard.js` | `packages/features/src/coaching` | MIGRATE | UI can be largely ported; API calls need updating to Supabase client. |
| **Pipeline Board** | `frontend/src/pages/PipelineBoard.js` | `packages/features/src/recruiting` | MIGRATE | Move to shared recruiting package for standard access. |
| **Player Evaluations** | `frontend/src/pages/PlayerEvaluation.js` | `packages/features/src/coaching` | MIGRATE | Contains complex state logic requiring strict typing during migration. |
| **ConnectGBB App** | `CONNECTGBB/src/app/*` | `packages/features/src/connectgbb` | REWRITE | Must convert Next.js App Router specific code to standard Vite/React. |
| **Stripe Handlers** | `backend/server.py` | `apps/web` or Edge Functions | REWRITE | Convert Python Stripe library implementation to TypeScript. |
| **Email Service** | `backend/email_provider.py` | `apps/web` or Edge Functions | REWRITE | Convert Python email wrappers to TypeScript utilities. |
| **Custom JWT Auth** | `backend/auth.py`, `frontend/src/context/*` | `packages/features/src/crm/contexts` | DEPRECATE | Rip out custom JWT; use pure Supabase Auth in target monorepo. |
| **Cloud Functions** | `functions/*` | `packages/supabase/supabase/functions` | MIGRATE | Port Cloudflare workers to Supabase Edge Functions. |
| **Database Schemas** | `backend/*.sql` | `packages/supabase/migrations` | MIGRATE | Consolidate scattered SQL files into standard Supabase CLI migration sequence. |
| **Admin Hub** | `frontend/src/pages/Admin*.js` | `apps/web/src/pages/admin` | MIGRATE | Port UI, ensure RLS strictly protects admin endpoints. |
| **UI Components** | `frontend/src/components/*` | `packages/ui/src/components` | REWRITE | Convert CRA components to strictly typed Tailwind variants in the `ui` package. |
| **Test Scripts** | `scripts/*.sh`, `tests/*` | `packages/ui` / `apps/web` | DEPRECATE | Discard manual Bash scripts; write proper Jest/Vitest suites in target. |
| **Deployment Configs**| `wrangler.toml`, `netlify.toml` | N/A | DEPRECATE | Target repo uses Turborepo and Vercel/standard builds. |
