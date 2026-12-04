# GovHelm Housing Website

The public website for **GovHelm Housing**, the housing management platform from Muneris:
an 18-page static site covering the platform, its documentation, and the
commercial model behind it.

GovHelm Housing is commercial software under a low-cost licence. The site says
so plainly rather than implying openness.

No build step, no dependencies, no framework. Every page is plain HTML served
as-is, sharing one stylesheet and one small progressive-enhancement script.

## Running it

Open `index.html` in a browser, or serve the directory over HTTP:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Any static host will serve it unchanged, including GitHub Pages (set the source
to this branch and the root directory).

## Layout

```
index.html              Home
about.html              About the project
features.html           What the platform does
modules.html            The 37 modules and their status
architecture.html       Two systems, the runtime, today against the target
integrations.html       Event envelope, boundary catalogue, Bridge migration
security.html           What is enforced today, specified, and missing
accessibility.html      Where the product stands against WCAG 2.1 AA
roadmap.html            Module status from the platform, and versioning
docs.html               Map of the platform repository documentation
api.html                The REST API the reference runtime serves
deployment.html         Running it: one image, and the distance to production
tour.html               Product tour: click-through video and 19 screenshots
comparison.html         How GovHelm Housing compares, with maturity markers
case-studies.html       Worked example: one damp and mould case end to end
faq.html                Licensing, cost, technical fit, risk
news.html               What has actually changed, from repository history
contact.html            Pricing, repository access, security

assets/css/site.css     The whole stylesheet, sectioned and commented
assets/js/site.js       Theme toggle, nav dropdowns, mobile menu
assets/img/favicon.svg  Site icon
```

## Brand

Applied from **GovHelm Housing sub-brand pack v1.0**. GovHelm Housing is an
*edition* of GovHelm, not a separate identity: it uses the GovHelm mark, wordmark
and typefaces, and owns only the `Housing` descriptor, Community Green as an
accent, and the product icon.

### Rules the pack states, and this site obeys

- **The lockup is artwork, never live text.** `assets/brand/lockup-horizontal.svg`
  on light, `lockup-horizontal-reversed.svg` on dark — the full-colour artwork must
  never go on a dark surface. Both are in the markup and CSS swaps them by theme.
  The link's accessible name comes from a visually hidden span, so it survives
  either state.
- **Community Green `#3FA46A` never carries text on a light surface** — it is
  2.83:1 and fails AA. Text green is always `#2E7D52` (`--brand`); the accent is
  confined to fills and marks (`--brand-fill`).
- **Minimum lockup width is 150px.** The header renders it at 187px, dropping to
  155px under 560px wide — never below the minimum.
- **Blue and green do different jobs.** Helm Blue `#2457D6` marks platform-level
  affordances (focus rings); Community Green marks housing-domain state. No
  element uses both for the same job.
- **Only the loaded weights are used.** Familjen Grotesk 500/600/700 for display,
  Archivo 400/500 for body, IBM Plex Mono 400/500 for data. `--w-bold`,
  `--w-semi` and `--w-med` exist so no rule can ask for a weight that would be
  synthesised.

### Colour tokens

The ten brand tokens are declared verbatim as `--gh-*` at the top of
`site.css` and mapped onto the site's roles. A handful of neutral steps are
derived where a UI needs more than ten values; each is commented as derived.
**The edition palette has no amber**, so the caution treatment uses Deep Teal
rather than an invented colour — worth a decision if you want a true warning hue.

### Typography is self-hosted

The pack's `fonts.css` points at Google Fonts. This site instead serves the
woff2 files from `assets/fonts/` (Latin and Latin Extended, 14 files, ~288 KB),
so no visitor request leaves the site to fetch a typeface — which also avoids the
third-party-transfer question a public sector buyer will ask. All three faces are
SIL OFL; `assets/fonts/OFL.txt` carries the licence.

Because font fetches are CORS-scoped, **the fonts do not load from `file://`** —
opening `index.html` directly falls back to Arial. Serve the folder over HTTP
(`python3 -m http.server`) to see it as deployed.

### Still placeholders

`govhelmctl`, `GOVHELM_ENV`, `X-GovHelm-*`, `registry.govhelm.dev`,
`charts.govhelm.dev` and the `govhelm-*` container names were invented before the
brand pack arrived. They need confirming against what you actually register.

## Editing

- **Content** lives directly in each `.html` file.
- **Design tokens** — colours, spacing, radii, type — are CSS custom properties
  at the top of `assets/css/site.css`. Change them there rather than in
  individual rules; light and dark values are defined in three matching blocks
  (`:root`, the `prefers-color-scheme: dark` block, and `[data-theme="dark"]`).
- **Navigation** is duplicated in the header, the mobile menu and the footer of
  every page. Adding or renaming a page means updating all three in each file.

## Things worth preserving

The site was built to the standard it describes, so a few properties are worth
keeping intact when editing:

- **Accessibility.** All text meets WCAG AA contrast in both themes; every
  link and button has an accessible name; the first tab stop is a skip link;
  the nav dropdowns are click-operated with `aria-expanded` and Escape support.
- **Works without JavaScript.** The script only adds the theme toggle and the
  menu behaviour. Every link is present in the markup regardless.
- **No horizontal scroll** at 390px; tables and diagrams scroll inside their own
  containers rather than stretching the page.
- **Theme-aware.** Pages follow the operating system theme by default and
  remember an explicit choice in `localStorage`.

## Where the content comes from

Feature content is taken from the platform repository, `MunerisUK/GovHelm-Housing`,
not from marketing drafts. When the platform changes, this site is downstream of it:

- **Module list** (`modules.html`) — the 26 manifests under `govhelm/modules/`.
- **Capability status** (`comparison.html`) — what is in the running build, verified by
  running it, rather than taken from a roadmap.
- **Screenshots and video** (`assets/shots/`, `assets/video/`) — captured from the real
  runtime with its seeded demonstration data, at `python3 -m runtime.server`.

### Re-capturing the media

The screenshots and the tour video are not hand-made. To refresh them after a platform
change, run the platform locally (`pip install -r requirements.txt`, `cd web && npm run
build`, `python3 -m runtime.server`) and drive it with Playwright, setting
`localStorage['govhelm.principal']` to the role that holds scope for each screen —
otherwise the screens render as access denials, which is the product working correctly
but a poor advertisement. Screenshots are WebP at 1440px (456 KB for 17); the video is
H.264 MP4, 56 seconds, 5.5 MB, with a WebP poster.

## Maturity markers

Capability claims are marked with one of three words, used precisely and
defined on `comparison.html`:

- **Deployed** — running in a live service, handling real cases.
- **Built** — code complete and in a released version you can run today.
- **Designed** — specified and scheduled, not yet written.

GovHelm Housing currently has **no Deployed capabilities**: it is pre-release, running in
pilot and evaluation environments only. `comparison.html` says so prominently
and `modules.html` marks each module. Keep these in step — a capability that
moves from Designed to Built must be changed in both places, and the roadmap
must agree.

## Content status

The copy describes GovHelm Housing as a pre-release product and is a first draft for
review rather than approved communications. Two things need a decision before
this is published:

- **No prices appear anywhere.** The site says the licence is low cost, scales
  with provider size rather than seats, and that a figure is given on the first
  call. Whether to publish an actual number is a commercial decision that has
  not been taken.
- **No contact details appear anywhere.** `contact.html` describes the routes
  in — sales, evaluation, support, security, accessibility — but carries a note
  where the addresses and phone numbers belong.

Every claim about the platform is sourced from the platform repository
(`architecture/README.md`, `architecture/data/status.json`,
`architecture/COMPETITIVE-INTELLIGENCE.md`, `runtime/README.md`, the ADRs and
the worked examples). When the platform changes, re-check the site against it;
where they disagree, the repository is right. `case-studies.html` is the
repository's damp and mould worked example, not a customer case study.

Commercial claims made on the site that need signing off: the annual
subscription model, statutory changes delivered under the licence, and
non-production environments not being separately licensed. Escrow, NDA code
review and the 60-day evaluation have been removed from the site.

`comparison.html` compares GovHelm Housing against four **archetypes** of housing system,
not four named vendors. No competitive analysis was supplied when the page was
written, and a supplier publishing invented capability claims about named
competitors is both unreliable and legally exposed. If you want named columns,
supply the verified analysis and the archetype columns can be replaced with
it — the page structure takes named vendors without change.

## Copyright

© 2026 Muneris. GovHelm and GovHelm Housing are trademarks of Muneris.
This website and its content are not licensed for reuse.
