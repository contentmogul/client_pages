# client_pages

Neutrally-named GitHub Pages site for client-facing pages — deliberately carries
no single client's name, so a link sent to one client never exposes another's.

- `creative-review/` — the multi-tenant Drive creative-approval viewer
  (`drive-assets.html` + that site's own `clients.json`/`config.json`), ported
  from `contentmogul/opallac-pages`. A client's URL:
  `https://contentmogul.github.io/client_pages/creative-review/drive-assets.html?folder=<driveFolderId>`.
- `server/` — the Cloud Run Express backend (`opallac-drive-sheets-api` service,
  name kept for continuity — it's an internal GCP resource, never client-facing)
  that the viewer calls for live Drive/Sheets reads. Deployed manually, no
  CI/CD wired up.
- `clients-registry.json` — the backend's OWN authorization allowlist (every
  client across every client-facing viewer site, merged into one file). This
  is NOT the same thing as a site's own `clients.json` (which only lists the
  client(s) that site's nav should display) — don't confuse the two, and
  don't point the backend at a single-client site's `clients.json`, or every
  other site's viewer loses its authorization and goes blank.
- The other files at repo root (`Perk-*.html`, `smb-colour-palettes*.html`,
  etc.) are unrelated pre-existing standalone one-off client report pages.
