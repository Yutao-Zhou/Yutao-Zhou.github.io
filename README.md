# Yutao Zhou's portfolio

Personal website at [yutaozhou.com](https://yutaozhou.com/), published from the `main` branch with GitHub Pages.

The homepage is served as static HTML in English at `/` (`index.html`) and Simplified Chinese at `/zh/` (`zh/index.html`). Edit content in both files and use matching section and project IDs so language links can carry the current anchor across pages. Both pages share `css/portfolio.css`, `js/portfolio.js`, and the project assets and downloads.

When changing the shared stylesheet or script, set its `?v=` cache key in both HTML files to the first 12 characters of the asset's SHA-256 hash.

## Appearance and content

- Light mode uses a blue and white palette. Dark mode uses charcoal and lime.
- The initial theme follows the visitor's system preference. The header switch stores an explicit choice under `portfolio-theme` in browser local storage.
- Project descriptions and experience entries are available in expandable sections. Direct links to project details automatically expand the relevant sections.
- The contact form continues to use the existing Formspree endpoint.
- The footer links to `legacy.html`, a complete snapshot of the previous homepage. Its original CSS, scripts, images, and downloads are retained.

## Validation

Run `npm test -- --runInBand`. Theme and navigation tests in `tests/portfolio.test.js` use the real homepage markup. The original template's JavaScript and regression tests are retained, but the new homepage loads only `js/portfolio.js`.

No build step is required to publish the homepage. The legacy Gulp workflow applies to the original template's SCSS and JavaScript, not the redesigned homepage.

All original content, images, files, and GIFs are the intellectual property of Yutao Zhou. Please contact the owner before reusing them.
