# BSI Digital Portfolio

A responsive static portfolio website for BSI Digital. Built with plain HTML, CSS and JavaScript.

## Contents

- `index.html` — complete single-page portfolio
- `hero.webp` — hero device composition (Petrified3D tablet + KuyTitipIbuMami laptop and phone)
- `reno.webp`, `bantuin.webp`, `petrified.webp` — web-development project previews
- `mobile.webp` — KuyTitipIbuMami mobile app preview
- `datacenter-dashboard.webp`, `project-dashboard.webp` — sanitized dashboard previews
- `bsi-mark.svg`, `favicon.svg` — BSI Digital brand mark

## Local preview

Open `index.html` directly in a browser. No package installation or build step is required.

## Cloudflare Pages deployment

This is a static HTML project. For a Cloudflare Pages project connected to this GitHub repository, use:

- Production branch: `main`
- Framework preset: `None`
- Build command: leave blank
- Build output directory: `.` (repository root)
- Root directory: `/`

Each commit pushed to `main` will trigger a production deployment when the Cloudflare Pages Git integration is connected to this repository. Pull-request branches may create preview deployments depending on the Cloudflare Pages settings.

## Public portfolio data note

Dashboard and mobile-app preview images have been sanitized to mask operational metrics, project/vendor identifiers, personal information and transaction figures before public hosting.

Live site: https://bsi-store.pages.dev/
