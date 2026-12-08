# REFLECT Study Website

A static participant-facing website for the REFLECT research study.

## Pages

- `index.html` — Home / About the Study
- `resources.html` — Resources (placeholder for study staff to populate)
- `team.html` — About the Team
- `contact.html` — Contact Us

## Deploying to GitHub Pages

1. Push this folder to a GitHub repository (e.g., `waldronlab/reflect-website`).
2. In the repository, go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch** and select `main` (or `master`), root `/`.
4. Click **Save**. GitHub will publish the site at `https://<org>.github.io/reflect-website/`.

## Customizing

- **Contact info**: Update email, phone, and address in `contact.html`.
- **Resources**: Replace the placeholder list items in `resources.html` with real links and documents.
- **Team**: Update bios, affiliations, or add/remove team members in `team.html`.
- **Colors/fonts**: All design tokens are in `css/style.css` under the `:root` block. The palette is drawn from the study logo: near-black/indigo backgrounds, hot magenta (`#ff2bd6`) primary accent, electric cyan (`#22e4f5`) secondary accent, and violet (`#6a2bd9` / `#8a5cf6`).
- **Logo & icons**: `images/reflect-logo.jpg` (1200px), `images/reflect-logo-600.jpg` (hero), `images/reflect-logo-nav.jpg` (header), plus `favicon.png` and `apple-touch-icon.png`.
