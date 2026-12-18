# HARBI Portfolio

A bilingual personal portfolio and service-management web application built with **Next.js 16**, **React 19**, **TypeScript**, and **Supabase**. It combines a public portfolio, customer-facing features, and a protected administration area.

> **Repository scope:** This repository contains the application source code. It does not include the private Supabase database schema, migrations, seed data, production credentials, or a configured Supabase project. A working deployment requires a separately prepared Supabase backend.

<!-- Technology badges -->
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-149eca?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ecf8e?logo=supabase)

## Contents

- [Features](#features)
- [Technology](#technology)
- [Requirements](#requirements)
- [Local development](#local-development)
- [Environment variables](#environment-variables)
- [Repository layout](#repository-layout)
- [Quality checks](#quality-checks)
- [Deployment](#deployment)
- [Security and privacy](#security-and-privacy)
- [Pre-publish checklist](PRE-PUBLISH-CHECKLIST.md)
- [Contributing](#contributing)
- [License](#license)

## Features

- Arabic and English interfaces with light and dark themes.
- Public portfolio pages for projects, services, skills/technologies, credentials, CV, and contact.
- Customer authentication, profile management, inquiries, and reviews.
- Protected administration pages for managing portfolio content, requests, and reviews.
- Supabase-backed API routes, server-side authorization, and media handling.
- Optional AI assistant integration through Puter.js and opt-in analytics.
- Sitemap, robots metadata, health endpoint, and security-related response headers.

## Technology

| Area | Technology |
| --- | --- |
| Application | Next.js App Router, React, TypeScript |
| Styling and client assets | CSS, HTML, browser JavaScript |
| Backend services | Supabase Auth, PostgreSQL, Storage |
| Validation | Zod |
| Automated checks | Node.js test runner, TypeScript, Next.js build, GitHub Actions |
| Package manager | pnpm 10 (`pnpm-lock.yaml`) |

## Requirements

- Node.js **20.9 or newer** (Node.js 22 LTS is used by the included CI workflow).
- pnpm **10.x**.
- A Supabase project configured with the database schema, RPC functions, Row Level Security (RLS) policies, Auth settings, and Storage bucket expected by the application.

The public repository does not provision or configure Supabase automatically. Admin access requires a valid Supabase user who has been granted the administrator role by the backend's trusted authorization mechanism. Creating an ordinary user account does not grant administrator access.

## Local development

1. Clone the repository and enter its directory:

   ```bash
   git clone <YOUR_GITHUB_REPOSITORY_URL>
   cd <REPOSITORY_DIRECTORY>
   ```

2. Install the exact dependency versions from the lockfile:

   ```bash
   pnpm install --frozen-lockfile
   ```

3. Create your local environment file:

   ```bash
   cp .env.example .env.local
   ```

   On Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env.local
   ```

4. Set the Supabase project URL and public client key in `.env.local`. Use a dedicated development Supabase project, not the production database, while developing or testing.

5. Start the development server:

   ```bash
   pnpm dev
   ```

6. Open `http://localhost:3000`.
   - Public portfolio: `/`
   - Administration login: `/admin/login`

## Environment variables

`.env.example` documents the required variable names without containing production credentials. Never commit `.env.local` or any file containing real credentials.

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes for Supabase features | URL of the Supabase project. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes for Supabase features | Supabase publishable/anon client key. This is designed for client use; it is not an authorization mechanism. Never put a service-role or secret key here. |
| `APP_ORIGIN` | Yes for production origin checks and canonical URLs | Exact application origin, e.g. `http://localhost:3000` locally and the HTTPS production origin in deployment. Do not add a path or trailing slash. |
| `ALLOW_INDEXING` | Optional | Set to `true` only when the intended production site should be indexed. Keep it `false` during development. |

The application does not require a Supabase service-role key in its public runtime environment. Do not add one unless a separately reviewed server-only feature explicitly requires it; never expose privileged keys through `NEXT_PUBLIC_` variables or browser code.

## Repository layout

```text
app/                    Next.js pages, API route handlers, auth, and metadata
  admin/                 Protected administration pages
  api/                   Server-side API route handlers
  auth/                  Authentication callback and password reset
components/              React administration components
lib/                     Server helpers and Supabase configuration
public/                  Public HTML, CSS, JavaScript, and image assets
legacy/                  Legacy administration preview source
scripts/                 Local smoke-check script
tests/                   Static/offline Node.js tests
.github/                 CI workflow, issue templates, and PR template
```

## Quality checks

Run the checks before publishing changes:

```bash
pnpm test:static
pnpm typecheck
pnpm build
```

Or run the complete release check:

```bash
pnpm check:release
```

The static/offline test suite does not replace integration tests against Supabase. Some database-dependent tests are intentionally skipped because private SQL migrations and seed data are not distributed in this public edition. The repository snapshot has not been integration-tested against a live Supabase project. Before production deployment, verify authentication, authorization, RLS, RPC functions, uploads, and Storage access against a dedicated non-production project.

## Deployment

This is a server-rendered Next.js application with API routes and authentication. Deploy it to a **Next.js-compatible hosting platform**; GitHub Pages alone cannot run its server-side features.

The repository includes `apphosting.yaml` for Firebase App Hosting runtime settings. Configure `APP_ORIGIN`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and `ALLOW_INDEXING` in the hosting provider's secure environment settings. Set `APP_ORIGIN` to the final HTTPS origin and review indexing behavior before launch. Follow the hosting provider's current deployment instructions for connecting the GitHub repository or deploying with its CLI.

## Security and privacy

- Do not commit `.env.local`, real environment values, credentials, private keys, database dumps, customer records, production logs, or private development reports.
- This source-only edition intentionally excludes private Supabase migrations, seed scripts, SQL exports, and database backups. The `lib/supabase/` directory contains application connection code, not database records.
- The root `.gitignore` excludes the `supabase/` directory and SQL/database export files to prevent accidental publication of private database material. If you later decide to publish reviewed migrations, change these ignore rules deliberately and inspect every SQL file first.
- The Supabase publishable/anon key is not a security boundary. Protect data with correct RLS policies and server-side authorization. Never expose a service-role key, database password, access token, or private signing secret.
- Review public assets and contact/social links before making the repository public. Confirm that profile photographs and other personal media are intended for public distribution.
- If a secret is exposed, revoke or rotate it immediately at its issuing provider. Removing it from the latest commit is not sufficient because it may remain in Git history, forks, caches, or logs.
- Never use a live production database for untrusted testing.

Report suspected vulnerabilities privately. See [SECURITY.md](SECURITY.md).

## Pre-publish checklist

Before creating a public GitHub repository, follow [PRE-PUBLISH-CHECKLIST.md](PRE-PUBLISH-CHECKLIST.md). It covers repository hygiene, local verification, Supabase production-readiness checks, and the first Git push.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes. Keep pull requests focused, avoid committing generated files or secrets, and run the release checks locally.

## License

No open-source license has been added to this repository. Unless the owner adds a license file, the source remains under the owner's default copyright. Public visibility on GitHub does not automatically grant permission to reuse, modify, or redistribute the code.
