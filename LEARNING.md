# kakshulabs-web — LEARNING.md

## Notes
- Hosted via GitHub Pages on `kakshulabs/kakshulabs.github.io` with custom domain `kakshulabs.com` managed on Cloudflare DNS.
- Public contact & app store support email: `support@kakshulabs.com` (routed via Cloudflare Email Routing to `kakshulabs@gmail.com`).

## Design system (redesign/claude-opus)
- One stylesheet (`/styles.css`) in cascade layers: `reset → tokens → base → layout → components → utilities`, print styles unlayered last. Use tokens (`--space-*`, `--step-*`, colour vars) rather than raw values.
- Every page shares the same chrome: skip link, `.site-header` (set `aria-current` on the active nav item), `.page-head` + `.breadcrumb` on inner pages, `<main id="main">`, `.site-footer`.
- Adding an app touches three places, each with a copy-paste comment in the HTML:
  1. Homepage `#apps` → copy an `<li class="app-entry">` (numbering is automatic).
  2. `/privacy/<app-slug>/` → copy `/privacy/document-1-tap/` (template steps at the top of that file), then add a row to `/privacy/` section 3.
  3. `/support/` → copy a row in "Support for each app".
- Lists of apps/policies are single-column ledgers (`.app-list`, `.index-list`), so 1 entry or 50 look equally balanced.
