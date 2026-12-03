# O'Reilly Adoption Dashboard — Kimbal

Static HTML dashboard of O'Reilly Learning adoption (30 Aug – 29 Nov 2026): monthly engagement, users, skills engaged and course completions.

- `index.html` — the dashboard (self-contained, no external dependencies)
- `staticwebapp.config.json` — Azure Static Web Apps config
- `.github/workflows/azure-static-web-apps.yml` — deploys on every push to `main`

## Deploy to Azure Static Web Apps
1. Azure Portal → Create **Static Web App** → Plan: Free → Source: **Other** (or GitHub, picking this repo).
2. If you chose *Other*: open the app → **Manage deployment token** → copy it.
3. In this repo: Settings → Secrets and variables → Actions → New secret `AZURE_STATIC_WEB_APPS_API_TOKEN` = the token.
4. Push to `main` (or run the workflow manually). The site URL appears on the Static Web App overview page.

> Data is from O'Reilly admin exports marked "Confidential & Proprietary" — keep the repo private and consider enabling access restrictions on the Static Web App.
