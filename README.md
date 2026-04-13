# NetClassix

NetClassix is a production-grade LMS for SMK TJKT focused on networking, cybersecurity, and system administration practice.

## Stack

- Next.js 15 App Router + TypeScript + TailwindCSS + ShadCN-style UI
- NestJS + JWT + Supabase Auth
- Supabase PostgreSQL, Storage, and Realtime
- OpenRouter AI integration using `mistralai/mistral-7b-instruct:free`

## Workspace

- `apps/web`: Next.js frontend
- `apps/api`: NestJS backend
- `supabase/schema.sql`: database schema, RLS, and seed-ready structures
- `docs/architecture.md`: solution overview

## Run

```bash
npm install
npm run dev:web
npm run dev:api
```

## Build

```bash
npm run build
```
