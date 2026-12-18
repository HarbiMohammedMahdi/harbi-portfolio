# Contributing

Thank you for considering a contribution to HARBI Portfolio.

## Before you start

- For substantial changes, open an issue first to discuss the proposed approach.
- Never include credentials, `.env.local`, customer data, database exports, or private production information in an issue or pull request.
- Do not make changes to the production Supabase project while developing or testing.

## Development setup

1. Install Node.js 20.9+ and pnpm 10.x.
2. Install dependencies with `pnpm install --frozen-lockfile`.
3. Copy `.env.example` to `.env.local` and use a dedicated development Supabase project.
4. Run `pnpm dev`.

## Before submitting

Run:

```bash
pnpm test:static
pnpm typecheck
pnpm build
```

If your change affects authentication, authorization, database access, or file uploads, include a description of the relevant manual/integration tests. Do not claim database behavior is verified unless it was tested against an isolated Supabase environment.

## Pull requests

- Explain the problem and the approach taken.
- Keep changes focused and document any environment or deployment changes.
- Include screenshots for meaningful UI changes where practical.
- Update documentation when behavior or setup instructions change.
- Confirm that no secrets, generated build output, or unrelated files are included.
