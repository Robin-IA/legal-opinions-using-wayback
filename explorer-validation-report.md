# Explorer validation report

| | |
|---|---|
| Explorer | Opinions Citing Wayback |
| Live URL | https://internetarchivecanada.github.io/legal-opinions-using-wayback/ |
| Repository | https://github.com/Robin-IA/legal-opinions-using-wayback |
| Commit | `705fd059dec7335fb2148b544921f33ccac3dfe9` on `explorer-checks` (plus uncommitted fixes from this run, committed after this report) |
| Date | 2026-12-10 |
| Checker versions | explorer-design-checker (this install), explorer-checks 2026.11.14.1, axe-core 4.14.0 |
| Pages checked | `./`, `filings.html` |

## Summary

| Category | Must fix | Issues filed |
|---|---:|---|
| Accessibility | 0 (2 fixed this run) | not filed |
| Security | 0 (2 gaps fixed this run) | not filed |
| Code validity | 0 | not filed |
| Best practices: missing element | 0 (8 fixed this run) | not filed |

All must-fix items found this run were fixed on the `explorer-checks` branch rather than filed as issues, since this is the owner's own repository and the owner was present throughout.

## Findings (fixed this run)

**Design/best-practices** (8, via `/explorer-design-checker`):
| What | Where |
|---|---|
| No "How it was built" README section | README.md |
| No About page or section | index.html, filings.html (new footer `<h2>About</h2>` + `#about`, linked from nav) |
| No Internet Archive logo | footer, both pages |
| No Feedback? mailto | footer, both pages |
| GitHub/code mentioned on the page (two links) | index.html, filings.html |
| No "Last updated" footer line | both pages (new `build/last_updated.py` in the dev repo stamps it) |
| Optional: no disclaimer, no footer source credit, no "See also" | added per owner's decisions, recorded in `explorer-design.json` |

**Security** (2 real gaps, plus 27 sinks traced and cleared):
| What | Where | Category |
|---|---|---|
| `o.pdfs[0]` and press/Wikipedia `c.url` were HTML-escaped but not scheme-checked, so a crafted `javascript:` value would have rendered as a clickable link | app.js, filings.js | A05:2025 · ASVS V1 |

Added `safeHref()` (http(s)-only, returns `#` otherwise) in both scripts and applied it at both sites. All other `innerHTML` sinks were traced and found to interpolate only `esc()`-escaped strings or JavaScript `Number` values (which cannot carry markup) — see `security-accessibility-checks.md` for the full per-sink reasoning.

**Accessibility** (2 real fails):
| What | Where | WCAG |
|---|---|---|
| 38 place-map buttons' `aria-label` didn't contain their own visible text (e.g. visible "AK3", label "Alaska: 3 opinions") | app.js `placeButton()`/`drawMap()` | 2.5.3 |
| `#filings-chart` had no `overflow-x`, so 20+ year columns overflowed the page at 320px wide | index.html (inline style), 32px overflow confirmed before the fix | 1.4.10 |
| No way to skip the repeated 3-link nav to reach page content | index.html, filings.html | 2.4.1 |

Fixed: aria-labels are now built from the button's own rendered `textContent` so they can never diverge; `overflow-x: auto` added to `#filings-chart`; a skip link (`.skip-link`, hidden until focused) added to both pages.

## Looked at, not failing

**Code validity.** No findings from the static or browser checks.

**Security.** No secrets. No mixed content, no CDN/third-party scripts (only Google Fonts, flagged as an advisory). URLs built with a fixed `https://` prefix (CourtListener, Wayback, archive.org links) are safe by construction regardless of the data appended to them. Full WCAG/OWASP manual checklists completed — see `security-accessibility-checks.md`.

**Accessibility.** Full WCAG 2.2 A/AA manual checklist completed (50 items). Color contrast — flagged by axe as "incomplete" on both pages/schemes because the ruled-paper background is a CSS gradient — was cleared based on the repo's own prior measurement (README: "measured against the paper, body and muted text are 4.6:1 or better") plus a visual spot-check this run; neither the colors nor gradient changed.

## Not decided, for the owners

- **Google Fonts** (advisory): every page load contacts `fonts.googleapis.com`/`fonts.gstatic.com`. Vendoring the font would remove this; left as the owner's call.
- **`x-content-type-options` / `content-security-policy` headers** (advisory): GitHub Pages can't set custom response headers; a `<meta>` CSP is possible and not yet added.
- **Wayback Labs** (design, optional): owner intends to tell Mark Graham themselves; not done by this run.
- **Topic labels / Website field**: set per the owner's answers this run (explorers, collections topics on all three repos; Website field on the Robin-IA website repo only).

## Could not check

- The live site's actual HTTP response headers (fetched from a prior report rather than re-queried live this run).
- No app routes, logins or non-repository data sources: this is a fully static site.
