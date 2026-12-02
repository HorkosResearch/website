# Horkos Research website

The Horkos Research website: plain HTML and CSS, no build step, no JavaScript, no third-party requests (no analytics, no CDNs, no external fonts, scripts or images). Fonts are self-hosted woff2 files under the SIL Open Font License.

## Page map

| URL | File | What it is |
| --- | --- | --- |
| `/` | `index.html` | Hero, ledger, §01 Mission, §02 Method, §03 Research (telemetry table), §04 Principles, §05 Contact |
| `/research/mcp-ecosystem` | `research/mcp-ecosystem.html` | MCP ecosystem security study (also shows the ledger) |
| `/research/slopsquatting-watch` | `research/slopsquatting-watch.html` | Slopsquatting watch |
| `/research/agent-card-watch` | `research/agent-card-watch.html` | Agent card watch |
| `/research/prompt-injection-benchmark` | `research/prompt-injection-benchmark.html` | Prompt-injection benchmark |
| `/research/model-supply-chain` | `research/model-supply-chain.html` | AI model supply chain study |
| `/ethics` | `ethics.html` | Ethics and disclosure policy (linked from security.txt `Policy:`) |
| `/crawler` | `crawler.html` | What our tools fetch, User-Agents, opt-out |
| `/updates` | `updates.html` | Dated updates log, newest first |
| (any missing URL) | `404.html` | "Not observed." page; Vercel serves it automatically |
| `/feed.xml` | `feed.xml` | RSS feed of the updates log |
| `/sitemap.xml` | `sitemap.xml` | Sitemap |
| `/robots.txt` | `robots.txt` | Allows all, points to the sitemap |
| `/og.png` | `og.png` | Share image (wordmark, headline, ledger; no AI art) |
| `/.well-known/security.txt` | `.well-known/security.txt` | Vulnerability-report contact ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)) |

Other files: `styles.css` (all styles), `favicon.svg` (the oath mark), `fonts/` (woff2 files and their OFL licences), `vercel.json` (security headers).

Vercel's `cleanUrls` serves `research/x.html` at `/research/x`; link to the clean URLs.

## Design system: "The Instrument Record"

The readout of a precision instrument crossed with a research journal: calm, exact, dated. Time-marks are the visual signature; precision over decoration; one accent; missing data is shown as missing.

**Tokens** live in the `tokens` layer at the top of `styles.css`. The CSS is organised in `@layer reset, tokens, base, layout, components, utilities`, plus a print stylesheet at the end.

**Colour** (OKLCH, no pure black or white):

| Token | Light ("paper") | Dark ("instrument panel") | Use |
| --- | --- | --- | --- |
| `--paper` | `oklch(97.6% 0.006 85)` | `oklch(17.5% 0.022 258)` | Background |
| `--paper-2` | `oklch(95% 0.008 85)` | `oklch(21% 0.024 258)` | Citation blocks |
| `--ink` | `oklch(21% 0.012 65)` | `oklch(93% 0.008 85)` | Text, heavy rules |
| `--ink-2` | `oklch(42% 0.012 65)` | `oklch(78% 0.014 250)` | Secondary text |
| `--ink-3` | `oklch(51% 0.012 65)` | `oklch(67% 0.018 250)` | Labels, metadata |
| `--rule` | `oklch(87% 0.008 80)` | `oklch(31% 0.022 258)` | Hairlines |
| `--rule-strong` | `oklch(70% 0.01 75)` | `oklch(45% 0.022 258)` | Underlines, future ticks |
| `--signal` | `oklch(55% 0.2 35)` | `oklch(70% 0.17 38)` | **Only** live markers, the current week, focus rings, link hover, selection |

Dark mode follows `prefers-color-scheme`. All text pairs pass WCAG AA (lowest: `--ink-3` on `--paper-2`, 4.98:1).

**Type:**

- Schibsted Grotesk (display and body), JetBrains Mono (labels, data, dates, status), Newsreader italic (the oath line on the home page only).
- Fluid modular scale `--step-n2` … `--step-6`: ratio 1.2 at 360px to 1.25 at 1280px, body 17–18px at 1.55 line-height, 68ch measure.
- Labels: small mono uppercase, +0.08em tracking, always followed by a hairline (`.label`).
- `tabular-nums` on all data, dates and tables; `text-wrap: balance` on headings, `pretty` on paragraphs.

**Space and rules:** 8px base (`--space-1` 0.5rem … `--space-8` 8rem); 1px hairlines, 2px heavy rules; radius 2px max; 12-column grid, content in columns 1–7, metadata rail in 9–12 (drops below on narrow screens).

**Status** is never colour alone. Every status has a shape and a word:

| Symbol | Label |
| --- | --- |
| ● (filled circle, signal colour) | Collecting data |
| ◇ (diamond) | Built, launching soon |
| ◐ (half circle) | In development |
| ○ (circle) | Planned |

The symbols are tiny inline SVGs in the generator output, so they look the same on every platform.

**Components:** top bar with the oath mark, datasheet rail (`.datasheet`), ledger (`.ledger`), method steps (`.steps`), telemetry table (`.telemetry`, rows stack on phones), principles list, abstract box, citation block (`.cite`), updates log (`.log`), 404.

**Don'ts:** no gradients, glows, blur, shadows, pill shapes, icon libraries, emoji, centred heroes, CTAs, stats, logos or testimonials. No JavaScript.

## Updating the ledger every week

The ledger is the row of ticks under the hero on `index.html` (and on `research/mcp-ecosystem.html`). Each week of the 52-week study is one line inside the `<svg>`, with its start date in a comment:

```html
        <use href="#lg-obs" x="230"/><!-- 2026-11-24 -->
        <use href="#lg-now" x="250"/><!-- 2026-12-01 -->
        <use href="#lg-fut" x="270"/><!-- 2026-12-08 -->
```

Each week, in **both** files:

1. On the `#lg-now` line, change `#lg-now` to `#lg-obs` (that week was observed), or to `#lg-miss` if the snapshot was missed.
2. On the next line, change `#lg-fut` to `#lg-now`.

That's it: no counts or dates to edit anywhere else. (The "missed snapshot" annotation is a `<line>` and `<text>` pair placed by hand above the 2026-10-06 week; copy that pair for any future miss.)

Kinds: `#lg-obs` filled tick (observed), `#lg-miss` hollow tick (missed snapshot), `#lg-now` signal tick with "NOW", `#lg-fut` small tick (week still to come).

## Editing

- Every page is plain HTML with the same head, top bar and footer. When you change one of those, change it on every page.
- The footer and each project page show "Last updated". Update them when you change content, and update `<lastmod>` in `sitemap.xml`.
- New update: add a `<div>` at the top of the log in `updates.html` and a matching `<item>` at the top of `feed.xml`.
- Never publish preliminary numbers. Findings appear only after responsible disclosure.

## Preview locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000/index.html. The simple server doesn't do clean URLs or the 404 page, so open `.html` paths directly.

## Deploy

Vercel deploys this repo as a static site: framework preset "Other", no build command, output directory = repo root. Every push to `main` deploys to production. If a push doesn't show up within a couple of minutes, use **Redeploy** in Vercel's Deployments tab (or push an empty commit).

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
