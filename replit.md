# Sentinel — Vulnerability Intelligence Platform

A hackathon-grade Centralized Vulnerability Intelligence Platform with attack-path analysis, RAG-based AI query, attack simulation, threat-evolution timeline, MITRE ATT&CK coverage, asset DNA profiles, and a SOC copilot. Dark, glass-morphic command-center UI.

## Architecture

pnpm monorepo with three artifacts:

- **`artifacts/vuln-intel`** — React + Vite frontend (dark command-center UI, mounted at `/`).
- **`artifacts/api-server`** — Express API backend mounted under `/api`. In-memory data store seeded on startup; status mutations mutate the in-memory array.
- **`artifacts/mockup-sandbox`** — Component preview server (unused by Sentinel).

Shared libraries:

- **`lib/api-spec`** — OpenAPI 3 spec at `lib/api-spec/openapi.yaml` (single source of truth). Run `pnpm --filter @workspace/api-spec run codegen` after changes.
- **`lib/api-zod`** — Generated Zod schemas + TS types via Orval. Custom `src/index.ts` resolves duplicate body-name conflicts between Zod schemas and TS types.
- **`lib/api-client-react`** — Generated TanStack Query hooks for the frontend.

## Data model (in-memory)

All seed data lives in `artifacts/api-server/src/data/seed.ts`:

- **9 assets** (web, API gateway, auth-svc, user-db, payments, vault, jenkins, S3 bucket, staging web)
- **14 vulnerabilities** spanning Log4Shell, XZ backdoor, ActiveMQ RCE, SQLi, vault token leak, Jenkins default creds, public S3 bucket, etc.
- **6 ranked attack paths** with full step-by-step traversal, narrative, and recommendations
- **MITRE ATT&CK tactic coverage** mapped across the inventory
- **Threat-evolution timelines** (Discovery → Disclosure → Exploit → Weaponization → Active → Patched)
- **AI query responses** with reasoning steps, citations, suggested actions
- **What-if simulations** parameterized by attacker profile (script_kiddie / insider / apt)
- **Per-vulnerability remediation plans** with effort/impact-tagged steps

The PostgreSQL database provisioned via `DATABASE_URL` is currently unused — the app is intentionally in-memory for hackathon iteration speed.

## Frontend pages (wouter)

- `/` Command Center dashboard
- `/vulnerabilities` and `/vulnerabilities/:id`
- `/attack-graph` (SVG-based interactive graph + path replay)
- `/assets` and `/assets/:id` (with Attack Surface DNA radar)
- `/copilot` (SOC chat interface)

## Development

- Restart the API server after backend changes: workflow `artifacts/api-server: API Server`.
- Restart the frontend after seed changes if Vite cache is stale: workflow `artifacts/vuln-intel: web`.
- `pnpm run typecheck:libs` validates shared libs; `pnpm --filter <pkg> run typecheck` validates individual artifacts.
