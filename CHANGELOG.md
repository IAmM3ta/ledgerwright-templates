# Changelog — LedgerWright templates

All notable changes to this site. Dates are ET.

## 2026-12-02

### Fixed
- Removed the dead LiTHOS link from the Memetic Media network footer on the homepage and the 404 page. `https://iamm3ta.github.io/lithos-studio/` returns 404 because the lithos-studio repo is private. No other links or copy changed.

## 2026-11-23 — staged Gumroad buy buttons

### Changed
- Product cards now have live "Buy on Gumroad" buttons (Cash Flow $14, Job-Cost $14, Bundle $24) pointing at ledgerwright.gumroad.com. The "coming soon" note, disabled placeholder spans, and "email me when ready" links are removed. JSON-LD offers include each product `url`. Prices are unchanged.
- This change is staged on a branch. It is not public until the branch is merged to `main` (GitHub Pages deploys from `main`).

## 2026-11-23 — v1.0.1 CI fix

### Fixed
- Pages deploys failed intermittently with 'No artifacts named "github-pages" were found' even though the artifact was uploaded: deploy-pages queried it about one second after upload, in the same job, before it was indexed. The workflow now uses separate build and deploy jobs (GitHub's reference layout) plus one retry after 30 seconds. Action versions unchanged (upload-pages-artifact@v5 + deploy-pages@v5 are a matched pair); concurrency was not cancelling runs (`cancel-in-progress: false`).

## 2026-11-23 — v1.0.0 launch

- First public version at https://iamm3ta.github.io/ledgerwright-templates/ (github.io; no custom domain yet).
- Shared Memetic Media template: header, network footer cross-linking all six sites, shared `css/site.css`.
- Full SEO set: title, description, canonical, OG/Twitter with 1200x630 `assets/og.jpg`, JSON-LD, sitemap.xml, robots.txt, favicons, alt text.
- GitHub Actions Pages workflow with a no-CNAME guard and an SEO smoke check.

### Verified (live, 2026-11-23 ET)
- Lighthouse 12.8.2 (mobile, headless Chrome) on https://iamm3ta.github.io/ledgerwright-templates/: Performance 100 · Accessibility 100 · Best Practices 100 · SEO 100.
- Pages settings: HTTPS enforced (`https_enforced: true`), no CNAME.

### Fixed
- Pages workflow: grant `actions: read` so deploy-pages@v5 can find the uploaded artifact (first deploy failed without it).
