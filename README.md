# Korista for your choir

This is a template for a choir's own installation of [Korista](https://github.com/TomHenning/korista),
a choir app for scores, rehearsal recordings, the calendar, attendance and messages.

Click **Use this template** to make your choir's repository, then follow Korista's
[getting started guide](https://github.com/TomHenning/korista/blob/main/docs/GETTING-STARTED.md).

## What is in here

- `branding/`: your logo and app icons. They start as Korista's neutral defaults; replace them
  with your own (see `branding/README.md`).
- `.github/workflows/deploy.yml`: deploys Korista, at the release pinned there, to Cloudflare
  with your logo and settings. It is skipped until the settings are in place.
- `.github/dependabot.yml`: opens a pull request when Korista has a new release.

Your settings (choir name, colours, Supabase and Cloudflare details) are GitHub variables and
secrets in this repository, not files. They are not copied from the template: this template
repository has its own, because it also runs Korista's public demo (Korista's `docs/DEMO.md`). The list is in the guide and at the top of
`deploy.yml`.

## Deploying

- **A push to `main` deploys**, for example after you change the logo.
- **New Korista release:** read the release note in the Dependabot pull request, run its
  upgrade steps (usually an SQL script in Supabase), then merge.
- **Database changes are never run by the deploy.** You run them in the Supabase SQL Editor.

The Worker's secrets are set once from your computer with `npx wrangler secret put` (see the
guide) and are never stored here.
