# Deployment and Security

## Hosting
- App: Vercel (Hobby plan), deployed automatically from the `main` branch
- Database: Neon PostgreSQL
  - `production` branch: the live site's database
  - `development` branch: local development and the Playwright tests

## Environment variables on Vercel
| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | Neon connection string for the `production` branch (pooled) |
| `AUTH_SECRET` | Secret that signs login cookies. Different from the local one |

## Build
- `postinstall` runs `prisma generate`, so the database client is created on every build
- `prisma.config.ts` reads `DATABASE_URL` with `process.env`, so generating the client does not need a database address
- Database tables are changed by running `npx prisma migrate deploy` against production from a developer machine, never during the build

## Putting demo data into production
`npx prisma db seed` replaces companies, locations, vehicles and bookings. Run it against production with a
password of your own:

    DATABASE_URL="<production direct URL>" SEED_ADMIN_PASSWORD="<your password>" npx prisma db seed

Never run the seed against production with the default development password.

## Security measures
- Passwords hashed with bcrypt; sessions in signed cookies
- Login required for booking and dashboards, with role checks on the server for company admins
- Every company query is filtered by the admin's company
- Prices are recalculated on the server; bookings use a database row lock
- Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`
- No secrets in the repository (checked with `git log` and `git grep`)
- Dependencies reviewed with `npm audit --omit=dev`

## Known gaps
- No rate limiting on login attempts
- No Content-Security-Policy header (the map's tiles and styles need a careful policy)
- No email verification or password reset
- Demo admin credentials are shared deliberately for reviewers and protect fictional data only

## Dependency audit
Reviewed with `npm audit --omit=dev` (what ships to production) before the first deployment.

| Finding | Severity | Action |
|---------|----------|--------|
| `cross-spawn` command injection (Windows batch files) | critical | Fixed by forcing a patched version with an npm `overrides` entry (`npm audit fix` was blocked by a bug in a pre-release npm). It only affects Windows development machines, not the deployed site |
| `effect` ReDoS in `Schema.TemplateLiteral`, reached through `@prisma/config` and `prisma` | high (reported 3 times through the dependency chain) | Accepted for now. The app does not use Effect or pass user input to it, as it only appears in Prisma's build-time tooling. The only automatic fix downgrades Prisma 7 to 6.x, which would break the app. Re-check after Prisma releases updates |

A full `npm audit` also lists moderate findings in development tools (testing and linting). These are not part of the deployed app.