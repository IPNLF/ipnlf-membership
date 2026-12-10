# IPNLF Membership landing page (prototype)

A single-page membership landing page for the International Pole and Line Foundation. Static HTML, no build step: `index.html` with fonts and most images embedded, plus `assets/`.

## Status: prototype, not for promotion

The page is deliberately **hidden from search engines** in three places. Remove all three when the page is approved to go live:

- the `<meta name="robots">` tag in `index.html`
- `robots.txt`
- the `X-Robots-Tag` header in `netlify.toml`

Before go-live, IPNLF should confirm:

- permission to quote the three named members (Whole Foods Market, EDEKA, World Wise Foods) and to show the member logos
- the figures quoted (60+ members, 30+ countries, 1.7bn people, $120,000 and $1M for the solar ice maker, 600+ fishers trained, ~300 festival participants)
- consent to use the "Who we are" portrait (`assets/who-we-are.jpg`) of an identifiable fisher

## Deploy

Netlify serves the repo root (`netlify.toml`, publish directory `.`). Every push to `master` redeploys.

## Editing

The page was built as a Claude artifact. If the artifact is edited and exported again, replace `index.html` and `assets/` from the export, then put back the robots meta tag.
