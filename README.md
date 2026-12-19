# AgencyOS

Operations system for agencies and service companies: clients, projects and phases, tasks, team, time tracking, finance, quotes, invoices, a white-label client portal and reports — on Next.js, TypeScript, Tailwind and Supabase.

Live: https://ehabmahmoudramadan-crypto.github.io/agencyos/

## Pages

Overview · Clients · Projects · Project Workspace · Tasks · Calendar · Team · Time Tracking · Finance · Quotes · Invoices · Client Portal · Reports · Settings

## Stack

- Next.js 15 (App Router, static export) + TypeScript + Tailwind
- Supabase for auth, Postgres and row-level security
- Framer Motion, dnd-kit, Recharts, Radix primitives

## Run locally

```bash
npm install
cp .env.example .env.local        # fill in the two public Supabase values
npm run dev                       # http://localhost:3000
```

Build a static bundle:

```bash
NEXT_PUBLIC_BASE_PATH=/agencyos npm run build   # outputs ./out
```

## Environment variables

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase publishable (anon) key — public by design, RLS enforces access |
| `NEXT_PUBLIC_BASE_PATH` | Base path for the static build (`/agencyos` on GitHub Pages) |

The service-role key is never used in the client.

## Database

SQL lives in `sql/`:

- `01_schema.sql` — tables, tenant helper functions, row-level security policies, the `create_agency_with_owner` signup function
- `02_seed.sql` — the Northwind Studio demo workspace, team, clients, projects, phases, tasks, time, quotes, invoices, approvals and a client-portal account
- `03_tenant_b.sql` — a second tenant used to prove isolation

Run them in order in the Supabase SQL editor.

### Tenant isolation

Every business table carries `agency_id`. Policies require `agency_id = current_agency_id()` (from the signed-in profile) and exclude the `client` role from staff access. Portal users see only their own client's projects, phases, files, approvals and invoices, and can only decide their own approvals or pay their own invoices.

## Accounts

| Purpose | Email | Password |
| --- | --- | --- |
| Agency owner (demo) | `demo@agencyos.app` | `AgencyOS2026!` |
| Client portal (Northwind) | `sara@northwind.com` | `AgencyOS2026!` |

## Deploy

`.github/workflows/deploy.yml` unpacks the built `site.tar.gz` and publishes it to GitHub Pages on every push to `main`.
