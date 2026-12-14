# SmartFill AI website

Responsive static website for SmartFill AI by **MasadaqMK**. Contact: [masadaqofficial@gmail.com](mailto:masadaqofficial@gmail.com).

## Preview

From the project root, run `npm run web:preview`, then open http://127.0.0.1:4173. No backend, external fonts, or build service is needed for the website.

## Deploy on GitHub Pages

1. Push this project, including `web/assets`, to a GitHub repository on `main` or `master`.
2. Open the repository **Settings → Pages → Build and deployment → Source**, and choose **GitHub Actions**.
3. Run **Actions → Deploy landing page → Run workflow**, or push a change inside `web/`.
4. Open the published URL shown by the deployment job.

The workflow publishes only `web/`. Relative links support both repository Pages URLs and custom domains. No deployment has been performed automatically.

## Pages and content

The site contains Home, Features, About, Product Guide, Contact, Privacy Policy, Terms of Use, Cookies & Storage, and Acceptable Use pages. All are static HTML with shared styling, responsive navigation, and real extension screenshots. No extension ZIP is distributed by the website.

`scripts/expand-web.py` maintains shared page templates and product/policy content. Run it after template edits; it preserves the home screenshot gallery. Shared styles are in `styles.css` and `pages.css`. Keep the legal pages aligned with actual product behavior when adding services or data collection.

## Refresh screenshots and verify

Run `npm run web:prepare` to build the extension, capture genuine screenshots with fictional fixture data, and copy them into `web/assets`. Requires Python and Playwright Chromium (`npx playwright install chromium`). This command does not create a download package.

Run `node scripts/verify-web.mjs` to check all nine pages at desktop, tablet, and mobile sizes, their internal links and anchors, mobile navigation, screenshot gallery, contact links, and the absence of ZIP links. Screenshots are written to `test-results/web-*.png`.
