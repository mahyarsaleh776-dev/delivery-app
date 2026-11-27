## My contributions (Mahyar)

Team project, forked from reham0138/delivey-app to showcase my part of the work.

**Backend (NestJS + MongoDB)**
- Set up the NestJS project structure and the shared API contract (`docs/API_CONTRACT.md`).
- Implemented JWT authentication with rotating refresh tokens, reuse detection, and role-based guards.
- Added admin user suspension, platform stats, and owner restaurant creation at registration.
- Wrote an idempotent seed pipeline and Jest tests.

**Frontend (React + TypeScript + Vite)**
- Shared UI components, login/register/profile pages, meal details.
- Typed API client with automatic token refresh and role-protected routes.
- Connected orders/checkout and the admin users page to the real API.

**AI-assisted work:** the final integration phase (customer reviews, admin orders/reviews pages, admin overview, cleanup, deploy readiness) was done with an AI coding agent (Devin), then reviewed, tested and verified by me.

**Live demo:** https://delivey-app.onrender.com
