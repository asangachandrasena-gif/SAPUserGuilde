# SAP B1 Guide

A single-page learning guide for SAP Business One: business processes, module guides, a Query Generator and a Report Library.

## Files
- `index.html` - the whole app (no build step, no dependencies)
- `_headers` - optional security headers used by Cloudflare Pages

## Deploy on Cloudflare Pages
1. Push these files to the root of a GitHub repository (a private repository works).
2. In Cloudflare: Workers & Pages > Create > Pages > Connect to Git, then pick the repository.
3. Framework preset: None. Build command: leave empty. Build output directory: `/` (the repository root).
4. Save and Deploy. The site is published at `https://<project-name>.pages.dev`.
5. To update the app, replace `index.html` in the repository and commit. Cloudflare redeploys automatically.

## Notes
- Sign-in and user accounts run in the browser only. They are stored in each visitor's own browser and are not real server-side security.
- Unofficial guide, not affiliated with or endorsed by SAP.
