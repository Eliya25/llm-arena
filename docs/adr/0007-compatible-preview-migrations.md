# ADR 0007: Compatible Preview migrations

Status: Accepted

GitHub Actions owns deployment to the public portfolio Preview. It builds one Vercel artifact from the exact passing commit, applies a backward compatible staging migration, deploys that artifact and requires the protected health route to return its exact success response. A failed candidate leaves the previous working Preview available. Database recovery uses a forward fix or provider snapshot because an automatic down migration can destroy data.

## Update, 2026-12-13

The GitHub Actions deploy workflow was removed in favour of Vercel's Git integration. Migrations are no longer applied automatically before a deploy, so they must be applied by hand and stay backward compatible with the running version.

## Update, 2026-12-14

Manual migrations left the demo database behind: the `ThreadShare` migration never reached it, so every saved thread page failed. Production deployments now run `prisma migrate deploy` in the `vercel-build` script before `next build`. Preview deployments still never change the schema.
