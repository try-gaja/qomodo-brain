---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-28 | company | home, product pages, FAQ, About, press, regional pages, guides, terms | curl -sL raw HTML: Webflow, server-rendered, every FAQ answer in the raw HTML; the press kit and release PDFs by curl and pdftotext | informativa-aziende and the commission calculator empty shells; /redirect/demo 404 |
| 2026-11-28 | company | trust centre, Trustpilot, LinkedIn records, press, podcasts | Firecrawl scrape and search | YouTube /about 404; LinkedIn as data-provider records |
| 2026-11-28 | competitors | PagoDIL, Alma, Satispay pages, AIO and Confcommercio lists, a ranking | curl -sL raw HTML, 30 reads | pagodil.it/esercenti returns the home; Alma LinkedIn failed on every engine; Alma Trustpilot blocked |
| 2026-11-28 | competitors | Cofidis and Satispay Trustpilot, LinkedIn record, third-party comparisons | Firecrawl scrape and search | none |
| 2026-11-28 | audience | Qomodo's releases on Drive, blog posts, job boards | curl -sL raw HTML and pdftotext; Firecrawl scrape for Trustpilot and Indeed | Indeed by curl blocked; LinkedIn jobs unsupported; Jooble a 60-character shell |
| 2026-11-28 | audience deep | legal commentary, OAM, Banca d'Italia, sector press, job ads | Firecrawl search and scrape, Exa search, curl | the Gazzetta Ufficiale full text timed out on both; OAM Access Denied to curl, scraper worked; StartupItalia Cloudflare; jobs_search reads Workable only |
| 2026-11-28 | narrative | Meta Ad Library, LinkedIn Ad Library | Chrome, Playwright held by another chat | the LinkedIn keyword search an error page |
| 2026-11-28 | voice | home stylesheet, logo, press kit zip, posts | curl -sL raw HTML and CSS; the press kit zip downloaded once | YouTube channel 404; the company's LinkedIn feed not read |
| _(none yet)_ | | | | |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
