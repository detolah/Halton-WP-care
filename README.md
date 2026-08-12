# Halton WP Care

WordPress maintenance plans for small businesses across Halton Region — Milton, Oakville, Burlington, Georgetown, and Halton Hills.

Live site: [haltonwpcare.ca](https://haltonwpcare.ca)

## Tech

Static HTML/CSS, served by a Cloudflare Worker with static assets and auto-deployed from this repository on every push to `main`. Includes a customer request form powered by FormSubmit with spam protection and a thank-you redirect.

All site files live in `public/` — that is the asset root `wrangler.jsonc` deploys, so it is the only place to edit them. Do not keep duplicate copies at the repo root; they will not ship.

A modern agency-style layout now powers both the home page and the dedicated ad landing page at `/request-for-website-maintenance/`, using a shared stylesheet for consistent branding and conversion-focused design.

## Services

- **Care Basic** — $79/mo CAD
- **Care Plus** — $149/mo CAD
- **Care WooCommerce** — $229/mo CAD

Contact: hello@haltonwpcare.ca
