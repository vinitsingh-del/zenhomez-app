# Zenhomez — Customer App & Zen Manager App

A working dual-app prototype for Zenhomez (home services). Single self-contained
`index.html` — no build step, no framework, deploys as-is to GitHub Pages.

**Live backend:** this is wired to a real hosted Postgres database on Supabase
(project `zenhomez-backend`, `ap-south-1`). Bookings, quotes, status updates,
photos, and payments write through to real tables — not `localStorage`. See
"Backend" below before this goes anywhere near real customer data.

## What's inside

- **Customer App** — OTP sign-in, bookings (active/past), a WhatsApp-style chat
  feed of status updates, photos, invoices, a Google-review prompt on close,
  and a "Schedule a free visit" flow for any of the 9 service categories.
- **Zen Manager App** — quote builder for all 9 categories off a shared rate
  card, quote send/accept/reject, ZENMAN assignment, status progression,
  photo upload, notes, payment recording, and a live rate card viewer.

Bottom tab navigation, a floating action button, dark theme, and full-photo
3D-tilt cards throughout — this has been through several redesign passes.

## Demo credentials

| Role | Phone | OTP |
|---|---|---|
| Customer (Rohit) | `9986054321` | `1234` |
| Customer (Ananya) | `9845012345` | `1234` |
| Zen Manager (Prakash) | `9000000001` | `1234` |

Any other 10-digit number signs in as a new guest customer.

## Backend

Schema, RLS policies, and a `reset_demo_data()` function live in this
Supabase project. The **anon key is intentionally public** in `index.html`
(same model as every Supabase frontend) — RLS is currently wide open to that
key because the app has its own custom OTP login rather than Supabase Auth.
**Before real customer data goes through this:** add Supabase Auth and
per-row ownership policies so a customer's key can only read their own rows.

Tables: `customers`, `zen_managers`, `zenmen`, `quotes`, `projects`,
`events`, `media`, `service_requests`.

## Running it

Just open `index.html` — no server, no build. To deploy: enable GitHub Pages
on this repo (Settings → Pages → Deploy from branch → `main` / root), then
visit `https://<your-username>.github.io/<repo-name>/`.

## Reset demo data

Settings tab (either app) → **Reset demo data**. This truncates and
re-seeds every table in the real database, not just your browser's local
copy — anyone else's browser will see the reset too.
