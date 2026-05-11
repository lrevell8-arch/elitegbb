# LEGACY FEATURE EXPORT

## 1. Intake Form & Registration
- **Description**: Comprehensive athlete registration form capturing ~40 data points including stats, media, and parental consent.
- **Source Paths**: `frontend/src/pages/IntakeForm.js`, `backend/server.py` (IntakeFormCreate Pydantic model)
- **Dependencies**: React Router, Axios, FastAPI.
- **Target Monorepo Destination**: `apps/web` (UI), `packages/features/src/crm` (Data/API)
- **Action**: REWRITE
- **Risk Level**: High (Critical path for user acquisition)

## 2. Coach Pipeline & Prospect Detail
- **Description**: Recruiting interface allowing coaches to view, filter, and track athlete prospects.
- **Source Paths**: `frontend/src/pages/CoachDashboard.js`, `CoachProspectDetail.js`, `PipelineBoard.js`
- **Dependencies**: Tailwind, custom Auth Context.
- **Target Monorepo Destination**: `packages/features/src/coaching` & `packages/features/src/recruiting`
- **Action**: MIGRATE
- **Risk Level**: Medium

## 3. Player Evaluation Engine
- **Description**: Admin/Scouting tool for grading players across multiple metrics and generating actionable reports.
- **Source Paths**: `frontend/src/pages/PlayerEvaluation.js`
- **Dependencies**: Custom component library.
- **Target Monorepo Destination**: `packages/features/src/coaching`
- **Action**: MIGRATE
- **Risk Level**: Medium

## 4. ConnectGBB Community Platform
- **Description**: Authenticated social network for players, coaches, and recruiters to share updates and communicate.
- **Source Paths**: `CONNECTGBB/src/app/*`, `backend/community_schema.sql`
- **Dependencies**: Next.js App Router, Tailwind.
- **Target Monorepo Destination**: `packages/features/src/connectgbb`
- **Action**: REWRITE (Next.js -> Vite)
- **Risk Level**: High

## 5. Stripe Subscriptions & Payments
- **Description**: Coach subscription tiers and athlete package purchases.
- **Source Paths**: `backend/server.py` (Stripe routes), `frontend/src/pages/CoachSubscription.js`
- **Dependencies**: Stripe Python SDK.
- **Target Monorepo Destination**: `apps/web` & Supabase Edge Functions
- **Action**: REWRITE (Python -> TS)
- **Risk Level**: High

## 6. Email & Notifications
- **Description**: Transactional emails for onboarding, password resets, and notifications.
- **Source Paths**: `backend/email_provider.py`
- **Dependencies**: SendGrid/Postmark SDKs.
- **Target Monorepo Destination**: Shared utilities in monorepo or Supabase Edge Functions.
- **Action**: REWRITE
- **Risk Level**: Low

## 7. Admin Hub & Impersonation
- **Description**: Global command center for support staff, including "Log in as user" capabilities.
- **Source Paths**: `frontend/src/pages/Admin*.js`, `frontend/src/components/ImpersonationBanner.js`
- **Dependencies**: React Context.
- **Target Monorepo Destination**: `apps/web/src/pages/admin`
- **Action**: MIGRATE
- **Risk Level**: High (Security sensitive)

## 8. Player Profile & Portal
- **Description**: Dashboard for athletes to update their media, metrics, and view evaluations.
- **Source Paths**: `frontend/src/pages/PlayerPortal.js`, `PlayerDirectory.js`
- **Dependencies**: React Router.
- **Target Monorepo Destination**: `packages/features/src/crm`
- **Action**: MIGRATE
- **Risk Level**: Medium
