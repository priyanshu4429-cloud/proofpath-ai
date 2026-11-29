# PROOFPATH AI

> **Build proof, not promises.**

## Live Product & Demo

- **Live Website:** [Open PROOFPATH AI](https://proofpath-ai-sooty.vercel.app)
- **Live Proof Lab:** [Try Proof Lab](https://proofpath-ai-sooty.vercel.app/proof-lab)
- **Narrated Demo Video:** [Watch the PROOFPATH AI Demo on Google Drive](https://drive.google.com/drive/folders/1LRbuqOPtOCrgQ54Zja2m45P5QnkznM3N)

PROOFPATH AI is an evidence-based AI career development platform that reconciles self-reported career claims with public GitHub evidence, rubric-checked diagnostics, curated prerequisite dependencies, and realistic, hour-constrained study roadmaps.

[Live Demo](https://proofpath-ai-sooty.vercel.app) · [GitHub Repository](https://github.com/priyanshu4429-cloud/proofpath-ai) · [Watch Demo](https://drive.google.com/drive/folders/1LRbuqOPtOCrgQ54Zja2m45P5QnkznM3N)

![Next.js](https://img.shields.io/badge/Next.js-16.4.6-000000?style=flat-square&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20RLS-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Production-000000?style=flat-square&logo=vercel)
![Vitest](https://img.shields.io/badge/Vitest-19%20Tests%20Passing-6E9F18?style=flat-square&logo=vitest&logoColor=white)

---

## What PROOFPATH AI Does

Students enter their profile, career goals, weekly study hours, resume claims, and optional public GitHub username. Instead of accepting self-reported skill lists at face value, PROOFPATH AI:

- Distinguishes unverified claims from verifiable public evidence.
- Analyzes non-fork public GitHub repositories while excluding forks deterministically before scoring.
- Classifies every skill into capped **T0–T3** evidence tiers to prevent overclaiming.
- Maps reconciled skills onto a curated, acyclic prerequisite dependency graph (DAG).
- Compares target career roles using weighted technical evidence alignment and claim-inflation gaps.
- Schedules adaptive weekly roadmaps bounded by 80% effective weekly study capacity.
- Provides a non-persisted **Career Twin** what-if simulator for role and effort exploration.
- Offers a **Proof Lab** with rubric-graded scenario diagnostics, gap-targeted project blueprints, and public repository audits.

---

## Core Product Features

- **Student Onboarding:** Four-step setup for profile, Career DNA, resume/GitHub evidence, and weekly study budget.
- **Resume / Self-Reported Claim Extraction:** Normalizes pasted resume text against a canonical allow-list to create `T1` claims.
- **Public GitHub Evidence Analysis:** Fetches public repositories server-side, inspects languages, topics, manifests, READMEs, tests, CI/Docker config, deployment URLs, and recency decay.
- **Deterministic Fork Exclusion:** Repositories with `isFork === true` are excluded before signal inspection or scoring.
- **Claim-vs-Evidence Skill Passport:** Side-by-side view of verified skills, unverified claims, repository provenance links, and *"What it proves / What it does not prove"* explanations.
- **Immutable Evidence Ledger:** Append-reconciled records with source, timestamp, signals, score contribution, and blind-spot notes.
- **Capped Evidence Tiers (`T0`–`T3`):** Hard server-side caps for `T0 Missing` (0%), `T1 Claimed-Only` (25%), `T2 Diagnostic` (55%), and `T3 Artifact-Backed` (80%).
- **Career Matching:** Weighted role alignment for *Frontend Engineer*, *Backend Engineer*, and *Full-Stack AI Engineer* with verified-only coverage and claim-inflation gap metrics.
- **48-Skill Validated Dependency DAG:** Curated static prerequisite graph validated with topological sorting and cycle detection.
- **Explainable Graph States:** Separates **Satisfied**, **Ready Next (Outer Fringe)**, **Blocked**, and **Claimed-Only** nodes with prerequisite rationales and downstream unlocks.
- **Accessible Graph Table Mode:** Keyboard-navigable table alternative alongside the visual DAG and mobile list fallback.
- **Adaptive Roadmap:** Prerequisite-ordered weekly sprints packed within an **80% effective weekly study budget** (`weeklyHours * 0.80`) with min/typical/max effort bands.
- **Roadmap Task Progress Updates:** Idempotent progress events and task status tracking (`todo`, `in_progress`, `completed`, `skipped`).
- **Career Twin What-If Simulator:** Non-mutating comparison of roles, weekly hours, hypothetical skill upgrades, readiness deltas, and overload alerts.
- **Diagnostic Proof Lab:** Rubric-graded scenario/debugging diagnostics capped at `T2` (55%, never `T3`).
- **Gap-Targeted Project Blueprints:** Structured project specifications targeting the highest-priority missing role skills (with deterministic fallback when no AI key is configured).
- **Public GitHub Repository Audit:** Validates canonical `https://github.com/{owner}/{repo}` URLs, rejects forks, never executes submitted code, and upgrades qualifying skills to `T3`.
- **JSON Evidence Export:** Portable passport export with taxonomy/engine versions and limitation disclosures.
- **Local Server Mode Fallback:** Authoritative in-memory server store isolated by HMAC-signed cookies when Supabase is not configured.
- **Supabase PostgreSQL Persistence:** Durable multi-user storage with Row Level Security (RLS) and cold-start hydration.

---

## Evidence Model

| Tier | Label | Confidence Cap | Signal Basis |
|---|---|---:|---|
| **T0** | Missing | `0%` | No resume, diagnostic, or public repository signal observed |
| **T1** | Claimed-Only | `25%` | Self-reported in resume text or checklist (`S_T1 = 20`) |
| **T2** | Diagnostic | `55%` | Rubric-evaluated scenario/debugging diagnostic (`round(25 + 30r)` if `r >= 0.5`, else `round(20r)`) |
| **T3** | Artifact-Backed | `80%` | Non-fork public GitHub repo (`35 + README(10) + tests/config(10) + deploy(12) + 13*decay`, `+8` for `>= 2` qualifying repos) |

### Important Limitations & Honesty Guarantees

- Evidence tiers and role coverage scores are **not hiring predictions**.
- Private repositories, offline work, coursework, NDA projects, and non-code skills may not be visible.
- **A missing public signal does not mean a student lacks the skill.**
- The system measures technical evidence alignment and study planning effort ranges—never employment probability, interview guarantees, or salary.

---

## Product Workflow

1. **Onboard:** Enter student profile, target role, and weekly study hours.
2. **Add Claims:** Paste resume text to extract canonical `T1` skill claims.
3. **Analyze Public GitHub Evidence:** Scan public repositories with automatic fork exclusion.
4. **Reconcile Claims with Evidence:** Compute `T0`–`T3` confidence caps and claim-inflation gap.
5. **Inspect Skill Passport:** Review exact repository links, provenance, and evidence ledger entries.
6. **Explore Prerequisite Graph:** Identify **Ready Next (Outer Fringe)** vs. **Blocked** skills.
7. **Compare Career Roles:** Evaluate weighted coverage and effort ranges across roles.
8. **Generate Adaptive Roadmap:** Schedule prerequisite-ordered sprints within 80% weekly capacity.
9. **Prove Gaps in Proof Lab:** Pass rubric diagnostics (`T2`) or submit original repositories (`T3`).
10. **Reassess Evidence:** Recalculate skill states, graph unlocks, and roadmap schedules deterministically.

---

## Screens & Routes

| Route | Purpose |
|---|---|
| `/` | Product entry screen with Bento evidence previews, connected loop overview, and demo launch. |
| `/onboarding` | Four-step wizard for student profile, career target, initial claims/GitHub, and weekly time budget. |
| `/dashboard` | Executive overview showing coverage gauge, tier counts, next 3 moves, roadmap progress, and recent evidence. |
| `/passport` | Claim-vs-evidence Skill Passport with tier filters, search/sort, provenance links, JSON export, and evidence ledger. |
| `/graph` | Explainable prerequisite DAG with node inspector drawer, zoom controls, mobile list, and accessible table mode. |
| `/roadmap` | Hour-constrained weekly sprint schedule (`weeklyHours * 0.80`) with effort bands, task modal, and status tracking. |
| `/twin` | Non-persisted Career Twin what-if simulator comparing roles, weekly hours, and hypothetical skill upgrades. |
| `/proof-lab` | Practical verification workspace for scenario diagnostics (`T2`), project blueprints, and GitHub repo audits (`T3`). |
| `/settings` | Runtime/persistence status, target role switcher, passport export/import inspection, demo reset, and profile deletion. |

---

## Technology Stack

- **Frontend:** Next.js `16.4.6` (App Router), React `19.3.0`, TypeScript `5`, Tailwind CSS `4.3.3`, `lucide-react`, `gsap` (`prefers-reduced-motion` aware), Day/Night theme support, and responsive desktop/tablet/mobile layouts.
- **Backend & Domain Engines:** Next.js App Router route handlers, Zod `4.6.7` request/output validation, HMAC-signed session handling (HTTP-only cookies), Deterministic evidence scoring engine, Skill dependency DAG, Adaptive roadmap engine, Career Twin simulation, and Proof Lab diagnostic and blueprint generation.
- **Database & Security:** Supabase PostgreSQL with a 20-table relational schema (`supabase/migrations/001_initial_schema.sql`), foreign keys, indexes, `updated_at` triggers, Supabase Row Level Security (RLS), server-authoritative write paths, `idempotency_key` uniqueness, SQL tier-cap checks, DAG cycle validation (`validate_skill_dag`), and safe persistence error mapping.
- **Integrations & Hosting:** GitHub public repository analysis (REST API with response caching and fork exclusion), optional AI orchestrator with strict Zod allow-list validation and deterministic fallback, and Vercel production hosting.
- **Testing & Quality:** `tsc --noEmit`, ESLint `9` (`eslint-config-next`), Vitest `5.1.2`, Next.js production build, headless Chromium QA across `1440×900`, `768×1024`, and `390×844`, and client-bundle secret auditing.

---

## Architecture Overview

```mermaid
flowchart LR
  U[Student Browser] --> UI[Next.js App Router UI]
  UI --> API[API Route Handlers + Zod + Auth]
  API --> SVC[Platform Services]
  SVC --> ENG[Pure Deterministic Domain Engines]
  SVC --> GH[GitHub Public API Adapter]
  SVC --> SUPA[(Supabase PostgreSQL + RLS)]
  SVC -. fallback when unconfigured .-> MEM[Local Server Mode Store]
```

- **UI Pages & Shell:** Collect user intent, render server-derived state, and switch Day/Night themes without authoritative browser scoring.
- **Route Handlers:** Enforce session auth, sliding-window rate limits, Zod validation, idempotency keys, and standardized JSON envelopes.
- **Platform Services & Domain Engines:** Pure TypeScript modules (`evidence`, `confidence`, `matching`, `graph`, `roadmap`, `twin`, `progress`) compute all scores, DAG states, and weekly schedules deterministically.
- **Persistence Layer:** Hydrates and syncs owned aggregates to Supabase PostgreSQL when configured, falling back to Local Server Mode only when Supabase credentials are absent.

---

## Security & Privacy

- `SUPABASE_SERVICE_ROLE_KEY` and `SESSION_SECRET` remain strictly server-only and are never exposed in client bundles.
- `.env.local` is ignored by `.gitignore` and must never be committed.
- Row Level Security (RLS) isolates all student-owned tables; browser clients have `SELECT`-only policies on server-authoritative tables (`evidence_records`, `student_skill_states`, `roadmaps`, `roadmap_weeks`, `roadmap_tasks`, `diagnostic_submissions`, `progress_events`).
- Database errors are mapped to safe codes (`PERSISTENCE_UNAVAILABLE`, `FORBIDDEN`, `INVALID_INPUT`) without leaking SQL or secret details.
- GitHub analysis inspects public repositories only and restricts project audits to canonical `https://github.com/{owner}/{repo}` URLs.
- Submitted Proof Lab answers and GitHub repository code are never executed.
- The platform never promises employment, salaries, interviews, or guaranteed readiness dates.

---

## Environment Variables

**Required (for Supabase persistence):**
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SESSION_SECRET`

**Optional:**
- `GITHUB_TOKEN` (raises public GitHub API rate limits)
- `LLM_PROVIDER` (defaults to `mock` deterministic fallback)
- `LLM_API_KEY`
- `ENABLE_PERSISTENCE` (`true` / `false`)

Create `.env.local` manually from the template below:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_server_only_service_role_key
SESSION_SECRET=generate_a_random_32_plus_character_secret
```

> Never commit `.env.local`, never paste real secrets into `README.md`, and never expose `SUPABASE_SERVICE_ROLE_KEY` in browser code.

---

## Local Development

```bash
git clone -b main https://github.com/priyanshu4429-cloud/proofpath-ai.git
cd proofpath-ai
npm ci
```

1. Create `.env.local` manually using the variable list above.
2. Apply `supabase/migrations/001_initial_schema.sql` in the Supabase SQL Editor.
3. Start the development server:

```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000).

---

## Local Server Mode

If Supabase environment variables are not configured, PROOFPATH AI automatically runs in **Local Server Mode**:
- Uses an authoritative in-memory server store isolated by HMAC-signed HTTP-only cookies.
- Intended for demos and local development only.
- **Progress resets when the server restarts.** Durable multi-session persistence requires Supabase mode.

---

## Database Migration

The authoritative schema lives at:

```text
supabase/migrations/001_initial_schema.sql
```

Running it in your Supabase SQL Editor creates all 20 relational tables, foreign-key and tier-cap `CHECK` constraints, indexes, `updated_at` triggers, the `validate_skill_dag` cycle detector, roadmap budget constraints, `idempotency_key` uniqueness, RLS policies, and role grants.

---

## Testing

Exact scripts from `package.json`:

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint
npm run test        # vitest run
npm run build       # next build
```

Verified quality results:
- **Typecheck:** Passed (`0` errors)
- **ESLint:** Passed (`0` errors, `0` warnings)
- **Vitest:** `19/19` tests passed across `engines.test.ts`, `persistence.test.ts`, and `security.test.ts`
- **Production Build:** `26` static and dynamic routes built cleanly
- **Headless Chromium QA:** Verified across all `9` routes at `1440×900`, `768×1024`, and `390×844` with `0` console errors, `0` page/server errors, `0` horizontal overflow, and verified interactive controls

---

## Deployment

- Deployed on **Vercel**: [https://proofpath-ai-sooty.vercel.app](https://proofpath-ai-sooty.vercel.app)
- Configure `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `SESSION_SECRET`, and `ENABLE_PERSISTENCE=true` in Vercel Project Settings.
- Never upload or commit `.env.local`.
- Run `npm run build` and verify all routes and `/api/passport` persistence after deployment.

---

## Demo Video

Watch the professional narrated walkthrough of the original live PROOFPATH AI product:

[Watch the PROOFPATH AI Demo on Google Drive](https://drive.google.com/drive/folders/1LRbuqOPtOCrgQ54Zja2m45P5QnkznM3N)

The approximately 1.5–2 minute demo covers:

Landing → Dashboard → Skill Passport → Skill Graph → Adaptive Roadmap → Career Twin → Proof Lab → Final CTA

The demo uses the original live PROOFPATH AI webpage, English professional narration, 16:9 presentation format, and no background music.

---

## Screenshots

Screenshots will be added alongside the narrated demo walkthrough.

---

## Project Status

- Production-ready MVP
- Live Supabase persistence verified
- RLS isolation verified
- Responsive QA verified
- Professional narrated demo video available
- Live Vercel deployment available
- Future improvements may include additional career roles, more evidence providers, richer authentication flows, and expanded diagnostics

---

## Project Notes

PROOFPATH AI was built as an evidence-first student career intelligence platform emphasizing deterministic verification, transparent skill provenance, and realistic study planning.

---

## Quick Access

- [Open the live PROOFPATH AI website](https://proofpath-ai-sooty.vercel.app)
- [Open the live Proof Lab](https://proofpath-ai-sooty.vercel.app/proof-lab)
- [Watch the narrated demo video](https://drive.google.com/drive/folders/1LRbuqOPtOCrgQ54Zja2m45P5QnkznM3N)
