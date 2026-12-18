# Pre-publish checklist

Use this checklist immediately before creating the public GitHub repository.

## Repository contents

- [ ] Confirm the project name, description, public contact details, social links, profile photo, and portfolio images are intended for public viewing.
- [ ] Confirm `.env.local` and all real environment files are absent.
- [ ] Confirm no Supabase service-role/secret key, database password, access token, private key, customer data, database dump, or production log is present.
- [ ] Keep private SQL migrations, seed scripts, and database exports out of this public source-only edition. Review `.gitignore` before changing its database exclusions.
- [ ] Do not add a `LICENSE` file unless you have chosen the terms under which others may use the code.

## Local verification

Run from the project root with Node.js 20.9+ and pnpm 10.x:

```bash
pnpm install --frozen-lockfile
pnpm test:static
pnpm typecheck
pnpm build
```

Or run all release checks with:

```bash
pnpm check:release
```

The offline test suite currently contains database-dependent tests that are skipped because the private SQL migrations and seed data are intentionally not part of this repository. Passing offline tests does not prove that the connected Supabase project is secure or correctly configured.

## Supabase and production readiness

- [ ] Verify RLS is enabled and policies are correct for every exposed table.
- [ ] Verify the `is_admin` and other required RPC functions exist and enforce authorization on the server/database side.
- [ ] Verify the `harbi-media` Storage bucket and its upload/download policies.
- [ ] Test registration, login, logout, password recovery, admin access, customer access, and media operations against a dedicated non-production Supabase project.
- [ ] Configure the required environment variables in the hosting provider's secure settings; never commit them to GitHub.
- [ ] Set `APP_ORIGIN` to the exact production HTTPS origin. Keep `ALLOW_INDEXING=false` until the public production site is ready to be indexed.

## First Git push

After creating an empty GitHub repository, run these commands from the project root, replacing the remote URL with your own:

```bash
git init
git add .
git status
```

Review the staged file list carefully. If anything private or unintended appears, stop and correct it before committing. Then:

```bash
git commit -m "chore: prepare HARBI Portfolio for GitHub"
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```

Do not push until the staged-file review and the security checks above are complete.
