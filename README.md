# knowbel.github.io

The website for Knowbel Reader, served by GitHub Pages at <https://knowbel.ai>
(previously <https://knowbel.github.io>, which redirects there).

Static pages with no build step, sharing `style.css`:

- `index.html`: the landing page. Its JSON-LD lists the Free plan and both Pro prices.
- `pricing.html`: plans and FAQ. Keep the figures equal to `server/plans.js` in the private app repo.
- `terms.html`, `privacy.html`, `refunds.html`: the legal pages, linked from the app, Stripe and Google sign-in's branding settings. Change the "Last updated" date with every edit, and for significant changes tell readers in the app or by email first (the terms promise 30 days).

GitHub Pages serves `/pricing` from `pricing.html`, so links leave out `.html`.
To preview locally, use a server that does the same, or open the `.html` files.

The landing page screenshots show the app with a sample Markdown lesson. The
Guided Deep Dive screenshot uses illustrative questions and an answer so it can
be captured without an AI provider account.

## The knowbel.ai domain

From launch, `knowbel.ai` is the Knowbel app itself. These pages are served at
`knowbel.github.io` with no custom domain, and a Cloudflare Worker in the
`knowbel-web` repo (`infra/site-worker/`) serves them at their knowbel.ai
addresses: the old home page at `/about`, then `/pricing`, `/terms`, `/privacy`,
`/refunds`, and the files they use (`/style.css`, `/favicon.png`, `/images/`,
`/robots.txt`, `/sitemap.xml`). Links between pages are absolute (`/pricing`,
`/about#study`), and "Open Knowbel" goes to `/`. A new page or top-level file
needs a matching route in the Worker.

Before launch (December 17, 2026 until launch), GitHub Pages served the site
at `knowbel.ai` directly through a `CNAME` file, with "Launching soon" in
place of links to the app. The setup below is kept for reference.

How the domain was set up, should it need redoing:

1. In Cloudflare DNS for `knowbel.ai`, add `A` records for the apex to GitHub Pages
   (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and a
   `CNAME` for `www` to `knowbel.github.io`. Set them to **DNS only** until GitHub has
   issued the certificate.
2. Merge, then in the repo's Settings → Pages confirm the custom domain and turn on
   **Enforce HTTPS** once the certificate is ready. Then the records can be proxied: the
   zone's SSL mode, Full (strict), accepts GitHub's certificate.
3. Verify `knowbel.ai` in Google Search Console with a DNS TXT record, and use it as an
   authorized domain in Google sign-in's branding settings.
