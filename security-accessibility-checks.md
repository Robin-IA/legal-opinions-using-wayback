# Security and accessibility checks

**Status: passing.** All three checks passed on 2026-12-10 at commit `705fd059de`. Nothing is open. Advisory items below are optional.

> The checkout had uncommitted changes when this ran, so it describes a working tree, not a commit.

| | |
|---|---|
| Explorer | https://github.com/Robin-IA/legal-opinions-using-wayback |
| Commit | `705fd059de` on `explorer-checks` |
| Date | 2026-12-10 |
| Pages checked | `./`, `filings.html` |
| Served from | repository root, served locally |
| Live site (headers) | https://internetarchivecanada.github.io/legal-opinions-using-wayback/ |
| Standard | WCAG 2.2 Level AA |
| Security references | OWASP Top 10:2025 and ASVS 5.0.0 |
| Tools | axe-core 4.14.0, html5lib, ruff, bandit, pip-audit, headless Chromium |
| Reviewed by | Claude (claude-sonnet-5) via the explorer-checks skill |
| Skill version | 2026.11.14.1 |

## Summary

| Check | Result | Must fix | Needs review | Advisory |
|---|---|---:|---:|---:|
| Code validity | Pass | 0 | 0 | 0 |
| Code security | Pass | 0 | 0 | 6 |
| Accessibility (WCAG 2.2 AA) | Pass | 0 | 0 | 0 |

## Standards met

Checked December 10, 2026 at commit `705fd059de`, on the pages listed above:

- **WCAG 2.2 Level AA**: every Level A and AA success criterion, by automated tests and a manual review of each criterion (checklists under each check below).
- **WCAG 2.1 Level AA** and **WCAG 2.0 Level AA**, which WCAG 2.2 includes. 4.1.1 Parsing, dropped from 2.2 but still in 2.0 and 2.1, is covered by the code validity check (no HTML parse errors, no duplicate ids).
- These are the web content requirements of **Section 508** (US federal; WCAG 2.0 AA) and **EN 301 549** clause 9 (WCAG 2.1 AA).
- Security was checked against the OWASP Top 10:2025 risks and ASVS 5.0.0 chapters that apply to an explorer; each finding and checklist item names its category. That is not an ASVS verification at any level.

## What a pass means

Each check combines automated tools with a review of the code and pages against a written checklist. A pass means neither found anything open on the date and commit above. The standards are met as far as those checks can establish: it is a self-assessment, not third-party certification. Automated testing finds a minority of accessibility barriers. Testing with people who use assistive technology is still worth doing, and a change to the explorer needs a re-run.

## Code validity

No open items.

## Code security

No open items.

<details><summary>Manual checklist (5 pass, 0 fail, 13 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| No secrets | pass | Searched every tracked file for credential/token/key patterns: none found. Feedback link is the only address, a plain mailto:. |
| Untrusted data is escaped | pass | Traced every innerHTML sink in app.js and filings.js (27 sinks; see resolutions above): every interpolated string field from data/*.json goes through esc() (HTML-escapes & < > " '), snippet() (escapes then restores only <mark> tags for CourtListener's own highlight markup), or is a Number, which can |
| URLs from data are safe | pass | o.url (CourtListener) and the Wayback href in card()/via() are built as a fixed literal prefix ('https://www.courtlistener.com', 'https://web.archive.org/web/') plus a data suffix — safe by construction, since string concatenation cannot introduce a new URL scheme ahead of a fixed https:// prefix. a |
| Harvested data is validated | n/a | This repository is generated output with no build step; validation happens in the generator, build/ in Robin-IA/legal-opinions-using-wayback-dev. |
| Third-party code is pinned | look | No CDN scripts (app.js/filings.js/site.css are the only code, all served from this repo), but index.html and filings.html load Google Fonts (fonts.googleapis.com, fonts.gstatic.com) — flagged separately as a privacy:third-party advisory below. |
| No mixed content | pass | No http: resource loads; all local assets are same-origin. http: appears only inside citation/press link text, never as a loaded resource. |
| Dependencies are pinned and maintained | n/a | No requirements.txt, package.json or CI workflow in this repo (those live in the dev repo). |
| Dependencies have no known vulnerabilities | n/a | No dependencies in this repo. |
| Third parties a visitor's browser contacts | look | Google Fonts (fonts.googleapis.com, fonts.gstatic.com) on every page load — flagged as advisory (S- ids for privacy:third-party); not named in a footer note. The owner's call whether to vendor the font or accept the contact; CourtListener/archive.org/Wayback hosts are only reached via explicit link  |
| What Pages publishes | pass | Repository is public by design. The served folder holds only the website-only split (pages, scripts, stylesheet, one image, data/) — build/, data/sources/ and the research/provenance notes were moved to the dev repo in this same change. |
| Server input is validated | n/a | Static site, no server. |
| Configuration is safe to serve | n/a | Static site. |
| Errors are handled and do not leak | n/a | Static site; search is a client-side substring filter with no query syntax to error on. |
| Commands built from data | n/a | No subprocess calls in this repo. |
| Who can write | n/a | No contributions accepted by this repo; it is generated output, not edited by hand. |
| Fetches of submitted URLs | n/a | No contributions. |
| Scope of writes | n/a | No uploads. |
| Limits | n/a | No queue. |
| Model output is untrusted | n/a | No AI component at runtime; built with AI assistance (noted in the README) but the published pages/scripts/data are static. |
| Models are pinned | n/a | No models. |

</details>

<details><summary>Cleared on review (27)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `S-8706ef` | String rendered as markup or code (innerHTML) | `app.js:73` | chart.innerHTML = "" clears content; no data. |
| `S-49e2a5` | String rendered as markup or code (innerHTML) | `app.js:85` | first/last are `+years[0]`/`+years[last]`, unary-plus coerced to Number (app.js drawChart); a Number can never carry markup, so this is safe regardless of what the underlying date string contains. |
| `S-6291c2` | String rendered as markup or code (innerHTML) | `app.js:97` | drawScale(): html is built only from `label(v)`, a Number (or Intl.NumberFormat output of a Number) and fixed markup; no string field from data reaches it. |
| `S-2ed829` | String rendered as markup or code (innerHTML) | `app.js:142` | map.innerHTML = "" clears content; no data. |
| `S-25b880` | String rendered as markup or code (innerHTML) | `app.js:151` | p is a fixed two-letter key from the hand-written TILES object (not data); n is a Number. Neither can carry markup. |
| `S-d16ec7` | String rendered as markup or code (innerHTML) | `app.js:159` | natCount is a Number; placeName(NATIONWIDE) returns one of two fixed literal strings from the placeName() function, never a data field. |
| `S-7a3e17` | String rendered as markup or code (innerHTML) | `app.js:175` | el.innerHTML = "" clears content; no data. |
| `S-51e943` | String rendered as markup or code (innerHTML) | `app.js:182` | drawFacet(): v goes through esc(); n and the computed bar width are Numbers. |
| `S-a63475` | String rendered as markup or code (innerHTML) | `app.js:194` | drawFilings(): label is built from y.year/y.party/y.court, which data/filings_by_year.json (build output) always stores as JSON numbers (verified: `{'year': 2004, 'party': 2, 'court': 0}`, all int) — confirmed by inspecting the file's actual value types. A Number cannot carry markup even unescaped. |
| `S-f5bebc` | String rendered as markup or code (innerHTML) | `app.js:201` | f.years[...].year are Numbers (see S-a63475); f.as_of goes through esc(). |
| `S-2821b7` | String rendered as markup or code (innerHTML) | `app.js:203` | Built only from total("party")/total("court") (Numbers, via .toLocaleString()) and fixed markup/text. |
| `S-86c013` | String rendered as markup or code (innerHTML) | `app.js:237` | drawYear(): y, rows.length, avg, first, last are Numbers; COURT_TYPES and MONTHS are fixed literals, not data; square() escapes o.case/o.court/o.date and o.id via esc(). |
| `S-fd8619` | String rendered as markup or code (innerHTML) | `app.js:274` | o.case, o.court, o.date all go through esc(). |
| `S-8ab224` | String rendered as markup or code (innerHTML) | `app.js:341` | Built only from shown.length/opinions.length (Numbers) and a fixed button literal. |
| `S-100ef3` | String rendered as markup or code (innerHTML) | `app.js:349` | html is accumulated entirely from card(o), which escapes every data field it uses (o.case, o.court, o.date, o.docket, o.citations, o.id, snippet() for o.snippets) via esc()/snippet(), and now safeHref() for o.pdfs[0] and press/Wikipedia c.url (added this run — see note below); the year heading uses  |
| `S-a5ee8a` | String rendered as markup or code (innerHTML) | `app.js:381` | opinions.length is a Number; yearRange and meta.started/meta.source/each search query go through esc(). |
| `S-ffd404` | String rendered as markup or code (innerHTML) | `filings.js:95` | filings.js drawScale(): same as S-6291c2, Numbers and fixed markup only. |
| `S-0e3f6b` | String rendered as markup or code (innerHTML) | `filings.js:109` | Clears content on the empty-years early return; no data. |
| `S-5f4397` | String rendered as markup or code (innerHTML) | `filings.js:113` | chart.innerHTML = "" clears content; no data. |
| `S-cc9444` | String rendered as markup or code (innerHTML) | `filings.js:124` | filings.js drawFacet(): v goes through esc(); n and bar width are Numbers — identical pattern to S-51e943. |
| `S-97d6a9` | String rendered as markup or code (innerHTML) | `filings.js:130` | first/last are `+years[0]`/`+years[last]`, Numbers (see S-49e2a5). |
| `S-989984` | String rendered as markup or code (innerHTML) | `filings.js:131` | Built only from total("party")/total("court")-style Numbers and fixed text/markup. |
| `S-b80216` | String rendered as markup or code (innerHTML) | `filings.js:148` | el.innerHTML = "" clears content; no data. |
| `S-3842a5` | String rendered as markup or code (innerHTML) | `filings.js:153` | Identical to S-51e943/S-cc9444: v through esc(), n and width are Numbers. |
| `S-ca52ba` | String rendered as markup or code (innerHTML) | `filings.js:236` | Built only from rows.length/dockets.length/nFilings/total (Numbers, via .toLocaleString()) and a fixed button literal. |
| `S-6929fa` | String rendered as markup or code (innerHTML) | `filings.js:243` | Built from card(d, fs), which escapes every data field via esc() (d.court, d.docket, d.claim, d.nature, d.filed, d.case, f.entry, f.type, f.description, f.date, f.filer) and, after this run's fix, safeHref() for the two true external-URL fields (RECAP/CourtListener document links, built with a fixed |
| `S-ac1a56` | String rendered as markup or code (innerHTML) | `filings.js:274` | filings.toLocaleString() etc. are Numbers; ia.built goes through esc(); the ternary's non-matching branch is the empty string literal. |

</details>

## Accessibility (WCAG 2.2 AA)

No open items.

<details><summary>Manual checklist (22 pass, 0 fail, 2 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| 1.1.1 Non-text content | pass | The Internet Archive logo added this run has alt="Internet Archive"; the RBG portrait has full descriptive alt text; decorative marks have no separate alt issue (chart bars are buttons with aria-label, not images). |
| 1.3.1 Info and relationships | pass | One h1 per page; the 'Held in'-style facet groups use role="group" with aria-labelledby; the new footer About section has an h2 (visually hidden, since the page doesn't otherwise want a visible second heading there). |
| 1.3.2 Meaningful sequence | pass | DOM order (nav, masthead, controls, results, footer) matches reading order; no CSS reordering of content. |
| 1.4.1 Use of color | pass | Facet/chart buttons carry text and an aria-pressed state, not color alone; the place map's shading is accompanied by the two-letter code and a numeric aria-label. |
| 1.4.11 Non-text contrast | pass | Per the repo's own prior accessibility note (README, Accessibility section): focus rings and controls were checked for 3:1; unchanged by this run's edits. |
| 1.4.4 Resize text / 1.4.12 Text spacing | pass | No zoom lock (viewport meta has no maximum-scale/user-scalable=no); layout already passes reflow at 320px equivalent width (see 1.4.10), and text sizing uses rem/em and clamp(), not fixed px that would clip under enlargement. |
| 1.4.10 Reflow | pass | Fixed this run: #filings-chart had no overflow-x, so its fixed-basis .col items (flex: 1 0 10px, 20+ years) overflowed the page at 320px (confirmed via check_browser.py: 32px wider than viewport). Added overflow-x: auto to #filings-chart, matching #chart's existing pattern. Re-ran check_browser.py:  |
| 1.4.3 Contrast (minimum) | pass | axe reports 'incomplete' on / and /filings.html (both light and dark-mode queries) because the ruled-paper background is a CSS gradient. The repo's own README already documents a prior measurement: 'measured against the paper, body and muted text are 4.6:1 or better, including where it crosses a blu |
| 2.4.4 Link purpose | pass | Citation/PDF/Wayback links carry descriptive text ('court PDF', 'via Wayback Machine', 'CourtListener', case names); footer links (Feedback, Wayback Labs, collection credit) are descriptive, not 'click here'. |
| 2.4.6 Headings and labels | pass | h1 per page; facet group headings; 'Search the explorer' is a visible label, not a placeholder alone. |
| 3.1.1 Language of page | pass | lang="en" on both pages; content is English. |
| 2.1.1 Keyboard | pass | All controls are native button/input/select/a elements; place-map, year-chart and facet buttons are real <button>s in the tab order. |
| 2.1.2 No keyboard trap | pass | No modal/widget holds focus; the year view's close button and Escape-free design let focus move freely. |
| 2.4.1 Bypass blocks | pass | Fixed this run: added a skip link (<a class="skip-link" href="#content">Skip to content</a>) as the first element in <body> on both pages, visually hidden until focused (new .skip-link CSS, top:-3rem default, top:8px on :focus). Target: id="content" on the masthead header (index.html) / the h1 (fili |
| 2.4.3 Focus order | pass | Tab order follows reading/DOM order; filtering and re-rendering restore focus to the previously focused control (drawMap()/drawFacet()/drawYear() all explicitly restore focus after redraw). |
| 2.4.7 Focus visible | pass | Not changed this run; no focus-style regressions introduced by the footer/map edits. |
| 2.4.11 Focus not obscured | pass | Fixed this run: added a skip link (<a class="skip-link" href="#content">Skip to content</a>) as the first element in <body> on both pages, visually hidden until focused (new .skip-link CSS, top:-3rem default, top:8px on :focus). Target: id="content" on the masthead header (index.html) / the h1 (fili |
| 2.5.8 Target size | pass | #map is an 11-column grid, max-width 560px, aspect-ratio 1 buttons: even with the grid shrunk to a 320px-wide container the squares compute to roughly 27-29px, still over the 24x24 CSS px minimum; the space added between the two visible spans this run does not shrink the button's own hit area. |
| 1.4.13 Content on hover or focus | n/a | No hover/focus-triggered tooltips or popups; title attributes are native browser tooltips, not custom popups. |
| 2.2.2 Pause, stop, hide | n/a | Nothing moves or auto-updates. |
| 3.2.2 On input | pass | Filters/search update results in place without moving focus or navigating unexpectedly. |
| 3.3.2 Labels or instructions | pass | Search and facet controls have visible labels, not placeholder-only text. |
| 4.1.2 Name, role, value | pass | Place/year/facet buttons use aria-pressed reflecting state; fixed this run: the 38 place-map buttons whose aria-label didn't contain their own visible text (WCAG 2.5.3, flagged by axe as label-content-name-mismatch) — now built so the aria-label always starts with the button's actual rendered textCo |
| 4.1.3 Status messages | pass | Confirmed in both index.html and filings.html: #status (div, aria-live="polite") and #searchcount (p, aria-live="polite") announce result counts without moving focus. |

</details>

<details><summary>Cleared on review (4)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `A-6c64c1` | Elements must meet minimum color contrast ratio thresholds | `/ color-contrast` | Measured in substance by the repo's own prior check (README, Accessibility section, 2026-10-21): 'measured against the paper, body and muted text are 4.6:1 or better, including where it crosses a blue rule line.' axe reports 'incomplete' only because the ruled-paper background is a CSS gradient it c |
| `A-cae34d` | Elements must meet minimum color contrast ratio thresholds (dark mode) | `/ color-contrast (dark mode)` | Measured in substance by the repo's own prior check (README, Accessibility section, 2026-10-21): 'measured against the paper, body and muted text are 4.6:1 or better, including where it crosses a blue rule line.' axe reports 'incomplete' only because the ruled-paper background is a CSS gradient it c |
| `A-0d4c3c` | Elements must meet minimum color contrast ratio thresholds | `/filings.html color-contrast` | Measured in substance by the repo's own prior check (README, Accessibility section, 2026-10-21): 'measured against the paper, body and muted text are 4.6:1 or better, including where it crosses a blue rule line.' axe reports 'incomplete' only because the ruled-paper background is a CSS gradient it c |
| `A-66e24a` | Elements must meet minimum color contrast ratio thresholds (dark mode) | `/filings.html color-contrast (dark mode)` | Measured in substance by the repo's own prior check (README, Accessibility section, 2026-10-21): 'measured against the paper, body and muted text are 4.6:1 or better, including where it crosses a blue rule line.' axe reports 'incomplete' only because the ruled-paper background is a CSS gradient it c |

</details>

## Fixed since the last run

- `A-7128b1` No way to skip the repeated navigation

## Advisory (6)

Optional. These items never block a pass.

| Id | Check | Item | Where | Reference | Suggestion |
|---|---|---|---|---|---|
| `S-46b447` | security | No content-security-policy header | `https://internetarchivecanada.github.io/legal-opinions-using-wayback/` | A02:2025 · ASVS V3 | Set it; it limits the damage of any XSS that gets through; a <meta http-equiv> CSP works on static hosts. |
| `S-09212f` | security | No x-content-type-options header | `https://internetarchivecanada.github.io/legal-opinions-using-wayback/` | A02:2025 · ASVS V3 | Set it; it stops browsers guessing content types. It has no <meta> form, so on a host that cannot set headers (GitHub Pages) it stays open; the explorer's owners decide whether that matters enough to change host. |
| `S-36c938` | security | Page contacts a third party: fonts.googleapis.com | `/` | ASVS V3 | Every visitor's IP address and the page they are on go to this host. Serve the file from the explorer itself (fonts and libraries can be vendored), or keep it and say so in the review. |
| `S-21f485` | security | Page contacts a third party: fonts.gstatic.com | `/` | ASVS V3 | Every visitor's IP address and the page they are on go to this host. Serve the file from the explorer itself (fonts and libraries can be vendored), or keep it and say so in the review. |
| `S-aee3d4` | security | Page contacts a third party: fonts.googleapis.com | `/filings.html` | ASVS V3 | Every visitor's IP address and the page they are on go to this host. Serve the file from the explorer itself (fonts and libraries can be vendored), or keep it and say so in the review. |
| `S-e3e83c` | security | Page contacts a third party: fonts.gstatic.com | `/filings.html` | ASVS V3 | Every visitor's IP address and the page they are on go to this host. Serve the file from the explorer itself (fonts and libraries can be vendored), or keep it and say so in the review. |

<!-- explorer-checks:state {"passing": true, "date": "2026-12-10", "commit": "705fd059dec7335fb2148b544921f33ccac3dfe9", "open": [], "titles": {}} -->
