# LEGACY REPO AUDIT

## Legacy Repo Overview
Repository: `lrevell8-arch/elitegbb`
Status: **Legacy Implementation** (Pending deprecation post-migration to `hoop-master-platform-v2`).
This repository contains a fragmented architecture consisting of a CRA React frontend, a monolithic Python FastAPI backend, a standalone Next.js application for community features, and several standalone scripts.

## Stack Summary
- **Frontend (`frontend/`)**: React 18, React Router DOM, Tailwind CSS (via CRACO).
- **Backend (`backend/`)**: Python FastAPI (`server.py`), Motor (AsyncIO MongoDB driver), Supabase Python Client.
- **Community App (`CONNECTGBB/`)**: Next.js App Router, Tailwind CSS, TypeScript.
- **Cloud Functions (`functions/`)**: Cloudflare Pages Functions.
- **Database**: Supabase PostgreSQL (with some legacy MongoDB fallback logic).

## Frontend Audit
- **Location**: `frontend/src/pages/*`
- **Architecture**: Single Page Application with heavy, monolithic page components.
- **Key Routing (`App.js`)**:
  - **Admin**: `/admin/*` (`AdminDashboard.js`, `PipelineBoard.js`, `ProjectDetail.js`, `PlayerEvaluation.js`)
  - **Coach**: `/coach/*` (`CoachDashboard.js`, `CoachProspectDetail.js`, `CoachSubscription.js`, `CoachCompare.js`)
  - **Player**: `/player/*` (`PlayerPortal.js`)
  - **Public**: `/`, `/intake`, `/forgot-password` (`Landing.js`, `IntakeForm.js`)

## Backend Audit
- **Location**: `backend/`
- **Core Server**: `server.py` is a monolithic 2,600+ line FastAPI application handling all auth, Stripe, and database operations.
- **Email**: `email_provider.py` contains raw SendGrid integrations.
- **Auth**: `auth.py` and JWT handling logic exist parallel to Supabase Auth, creating synchronization risks.
- **Models**: `models.py` and `schemas.py` contain Pydantic validation models.

## CONNECTGBB Audit
- **Location**: `CONNECTGBB/src/app`
- **Architecture**: Next.js 14 App Router.
- **Routing**: Fragmented into route groups `(admin)`, `(coach)`, `(member)`, `(public)`.
- **Note**: This fundamentally clashes with the Vite architecture of `apps/web` in the target monorepo, requiring a rewrite of React Server Components to standard Vite client components.

## Database / Supabase Audit
- **Location**: `backend/*.sql`
- **Schemas**: Custom SQL files (`community_schema.sql`, `supabase_schema.sql`, `fix_columns.sql`) are scattered and not managed by a unified migration tool (like Supabase CLI).
- **RLS**: Row Level Security policies exist (`fix_rls_for_cloudflare.sql`) but require rigorous review before import.

## Auth Audit
- **Frontend**: Custom `AuthContext`, `CoachAuthContext`, and `PlayerAuthContext`.
- **Backend**: Uses custom JWT token generation (`create_access_token`) instead of relying solely on native Supabase session management.

## Stripe / Payment Audit
- **Logic**: Contained directly within `backend/server.py`.
- **Pricing**: Hardcoded product packages (`starter`, `development`, `elite_track`) and Coach tiers (`basic`, `premium`, `elite`).
- **Webhooks**: Required porting to standard Next.js or Supabase Edge Functions.

## Cloudflare / Deployment Audit
- **Configs**: `wrangler.toml`, `firebase.json`, `netlify.toml`, `vercel.json` are all present, indicating multiple disjointed deployment targets.

## Admin & Evaluation Builder Audit
- **Admin Hub**: `frontend/src/pages/AdminDashboard.js` handles data ingestion and user impersonation.
- **Evaluations**: `frontend/src/pages/PlayerEvaluation.js` manages complex scouting metrics.

## Forms / Imports / Deliverables Audit
- **Intake Form**: `frontend/src/pages/IntakeForm.js` is a massive monolith form tracking ~40+ athlete fields.
- **Scripts**: `scripts/load_simple_players.js`, `scripts/load_test_projects.js` manage bulk data.

## Tests / CI Audit
- **CI/CD**: Missing standardized GitHub Actions workflows.
- **Tests**: `backend/tests/` and `scripts/test_*.sh` represent manual Bash/Python test scripts rather than an automated CI test suite.

## Privacy & Security Risks
- **Authentication**: Dual-auth system (custom JWT vs Supabase) creates token lifecycle vulnerabilities.
- **Secrets**: Numerous `.sh` scripts and `server.py` may contain hardcoded fallback logic or exposure risks.

## Migration Blockers
- **CONNECTGBB Rewrite**: The Next.js App Router code must be translated to Vite/React Router.
- **Backend Translation**: The Python FastAPI `server.py` must be rewritten as TypeScript Supabase Edge Functions or Next.js/Vite server actions.

## Recommended Phase 4 Handoff
Proceed to **Phase 4: Cross repo migration plan**. Map the legacy features identified here into a strict porting schedule to `hoop-master-platform-v2`.
