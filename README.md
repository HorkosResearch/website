# Horkos Research website

The one-page site for Horkos Research: plain HTML and CSS, no build step, no JavaScript, no third-party requests.

| File | What it is |
| --- | --- |
| `index.html` | The page |
| `styles.css` | All styles (light and dark mode) |
| `favicon.svg` | Text-only "H" favicon |
| `vercel.json` | Security headers (strict CSP, no framing, no referrer) |
| `.well-known/security.txt` | Vulnerability-report contact ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)) |

## Preview locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Vercel deploys this repo as a static site: framework preset "Other", no build command, output directory = repo root. Every push to `main` deploys to production.

## Upkeep

- `security.txt` has an `Expires` date (2027-11-28). Push it forward before then.
- When horkosresearch.com is live, add `<link rel="canonical">` and `og:url` to `index.html`, and a `Canonical:` line to `security.txt`.
