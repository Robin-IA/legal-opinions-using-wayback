# Explorer design checks

**Checked December 10, 2026** for Robin-IA/legal-opinions-using-wayback against the explorer best practices ([internetarchivecanada/Documentation-Explorer-Best-Practices](https://github.com/internetarchivecanada/Documentation-Explorer-Best-Practices)).

**Status: open items.** 1 missing. 17 to look at by eye. 1 optional to decide.

**This report covers the design elements only.** Accessibility, security and code validity are in their own report, [security-accessibility-checks.md](security-accessibility-checks.md).

## Basis

| | Item | Detail |
|---|---|---|
| look | Best-practices guide | changed since these checks were written: README.md (now 1804658, 2026-11-14); docs/explorer-elements.md (now 1804658, 2026-11-14). Read the change and update check_design.py if a requirement moved. |

## Repository

| | Item | Detail |
|---|---|---|
| pass | Repository description | Explorer of court opinions that cite the Wayback Machine, from CourtListener and RECAP — the published website only. Developed at Robin-IA/legal-opinions-using-wayback-dev; open an issue there to collaborate or ask questions. By Robin Fay, Democracy's Library. |
| look | Topic labels (suggestion) | suggested, not required: none of democracys-library, explorers, collections, documentation, qc, tools. Setting topics needs admin or maintain access |
| pass | Public | public |
| pass | GitHub Pages | https://robin-ia.github.io/legal-opinions-using-wayback/ |
| look | Website link on the repository | none set: put the live address in About → Website |
| look | README: what it does | no heading, but it opens with: Court opinions and federal court filings that cite the Wayback Machine, on a timeline.… |
| pass | README: how it was built | heading “how it was built” |
| look | README: how to use it | no section; required only for a tool |

## Requirements on the page

| | Item | Detail |
|---|---|---|
| pass | Title: <title> | Opinions Citing Wayback |
| look | Title: visible <h1> | “Court opinions citing the Wayback Machine” differs from <title> “Opinions Citing Wayback” |
| pass | Brief description | Court opinions that cite the Wayback Machine, on a timeline. From CourtListener. |
| look | About page | links to #about: check it describes the project, source, dates and topics |
| look | About: source of materials | names wayback machine, archive.org, internet archive: check it says where the items come from |
| look | About: dates covered | mentions 2026: check these are the dates the material covers |
| look | About: topics covered | if applicable: read the About page |
| look | About: when the numbers were taken | no “numbers are from <date>” found: needed if the page shows counts |
| look | About: what is left out | nothing found saying what is left out: read the About page |
| pass | Link to the Internet Archive | https://archive.org/ |
| look | Links to the collections | 1 link(s), e.g. https://archive.org/details/usfederalcourts: check every source collection is linked |
| pass | Internet Archive logo | alt “Internet Archive” |
| pass | Feedback? mailto | info@archive.org, subject “Opinions Citing Wayback” |
| pass | Nothing about the code on the page | no GitHub mention or link |
| look | About: what it is written in | no language or tools named (“Written in HTML and JavaScript…”) |
| pass | No security or validity claims | none on the page |
| pass | Accessibility statement | …keyboard shortcuts, so it supports WCAG 2.1 success criterion 2.1.4, Chara… |
| pass | Last updated | footer <time datetime="2026-12-10T18:02-05:00"> |
| skip | Democracy's Library logo | not a Democracy's Library project (recorded decision) |
| FAIL | Accessibility and security report | no security-accessibility-checks.md: run /explorer-checks |

## Optional elements

| | Item | Detail |
|---|---|---|
| look | Disclaimer | …eriment from the Internet Archive; not an official publication of the federal courts,…: check it reads right |
| look | Source credit in the footer | footer links https://archive.org/details/usfederalcourts: check it reads right |
| look | See also | https://wayback-labs.sf.archive.org/: check it reads right |
| skip | Why the archive matters | declined: CourtListener/RECAP originals are still live; not an archive-only case |
| ask | Wayback Labs listing | telling Mark Graham it is live, for potential inclusion in Wayback Labs; the owner's decision |

Decisions about optional elements are in `explorer-design.json`.
