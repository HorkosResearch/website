# Horkos Research website

The Horkos Research website: plain HTML and CSS, no build step, no JavaScript, no third-party requests (no analytics, no external fonts or scripts). Typeface: Martian Mono (SIL OFL 1.1, self-hosted in `fonts/`).

## Page map

| URL | File | What it is |
| --- | --- | --- |
| `/` | `index.html` | Mission, method, research areas, principles, contact |
| `/research/mcp-ecosystem` | `research/mcp-ecosystem.html` | MCP ecosystem security study |
| `/research/slopsquatting-watch` | `research/slopsquatting-watch.html` | Slopsquatting watch |
| `/research/agent-card-watch` | `research/agent-card-watch.html` | Agent card watch |
| `/research/prompt-injection-benchmark` | `research/prompt-injection-benchmark.html` | Prompt-injection benchmark |
| `/research/model-supply-chain` | `research/model-supply-chain.html` | AI model supply chain study |
| `/ethics` | `ethics.html` | Ethics and disclosure policy (linked from security.txt `Policy:`) |
| `/crawler` | `crawler.html` | What our tools fetch, User-Agents, opt-out |
| `/updates` | `updates.html` | Dated updates log, newest first |
| `/feed.xml` | `feed.xml` | RSS feed of the updates log |
| `/sitemap.xml` | `sitemap.xml` | Sitemap |
| `/robots.txt` | `robots.txt` | Allows all, points to the sitemap |
| `/og.png` | `og.png` | Share image (wordmark, text only) |
| `/.well-known/security.txt` | `.well-known/security.txt` | Vulnerability-report contact ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)) |

Other files: `styles.css` (all styles), `favicon.svg`, `fonts/` (Martian Mono woff2 and its OFL licence), `vercel.json` (security headers).

Vercel's `cleanUrls` serves `research/x.html` at `/research/x`; link to the clean URLs.

## Editing

- Every page is plain HTML with the same head, top bar and footer. When you change one of those, change it on every page.
- Each project page has a "Last updated" date. Update it when you change that page, and update `<lastmod>` in `sitemap.xml`.
- New update: add a `<div>` at the top of the log in `updates.html` and a matching `<item>` at the top of `feed.xml`.
- Never publish preliminary numbers. Findings appear only after responsible disclosure.

## Preview locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000/index.html. The simple server doesn't do clean URLs, so open `.html` paths directly.

## Deploy

Vercel deploys this repo as a static site: framework preset "Other", no build command, output directory = repo root. Every push to `main` deploys to production.

## TODO when horkosresearch.com is live

- [ ] Add the domain in Vercel (Project → Settings → Domains) and set the DNS records it shows.
- [ ] Redirect `horkosresearch.vercel.app` to `horkosresearch.com` (Vercel domain settings).
- [ ] Add `<link rel="canonical" href="https://horkosresearch.com/...">` and `og:url` to every page (each page has a `TODO(domain)` comment in its head).
- [ ] Switch `og:image`, `twitter:image`, `feed.xml`, `sitemap.xml`, `robots.txt` and the "How to cite" URLs to the new domain.
- [ ] Add `Canonical: https://horkosresearch.com/.well-known/security.txt` to `security.txt` and update its `Policy:` URL.

## Open items (hidden from the site until filled)

- [ ] `crawler.html`: User-Agent strings for the MCP study and the slopsquatting watch.
- [ ] Each project page, "Code and data": add the code and data licence names.
- [ ] Each project page: add a "Related work" section with links to prior research.
- [ ] `research/mcp-ecosystem.html`: link `github.com/horkosresearch/mcp-longitudinal` once it is public.
- [ ] `research/agent-card-watch.html`: link `github.com/horkosresearch/agent-card-watch` once it is public.

## Reminders

- `security.txt` expires **2027-11-28**. Push the `Expires` date forward before then.
