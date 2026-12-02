---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-28
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-28 | status: active | trust: trusted | weight: 0.75 | source: https://www.qomodo.me/ · 05-projects/complete-your-brain/history.md -->

**An account scores from 0 to 100 on how well it fits Qomodo, read from outside: its sector, its size, who pays its bills, the front office that would run the requests, and above all whether its site already shows that it splits bills.** The weights are our reading of the public sources on 2026-11-28, with no closed deal behind them, and are re-derived after the first 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 2 | Industry | dental practice, veterinary clinic, car repair shop, body shop or tyre dealer, **20** | gym, beauty centre, spa, or another service sold on a quote, **10** | unrelated, **0** |
| 3 | Size | one site with a front office, about 3 to 15 people, **15** | a solo practitioner, or a network of sites, **8** | / , **0** |
| 4 | Their customers | consumers paying out of their own pocket for care, a pet or a vehicle, **10** | clients paying for a wellness package, **5** | bills paid by insurers or companies, **0** |
| 5 | The role that opens the door | a practice manager, office manager or acceptance lead named on the site or on LinkedIn, **10** | only the owner and the clinical team named, **5** | nobody named, **0** |
| 6 | The technographic tell | a payments or "finanziamenti" page on the merchant's own site that offers instalments, in house or through a credit company, **20** | a payments page with cards only, **10** | no payments page, **0** |
| 7 | Momentum | a new site, a second location or a renovation in the last twelve months, **10** | in the last twenty-four, **5** | none, **0** |
| 8 | Hiring into the function | several front-office, reception or acceptance roles open, **5** | one role, **3** | none, **0** |
| 9 | Management software | a software that integrates Qomodo, Smart Vet, Wincar or the Rapidoo network, **10** | another management software, **5** | none read, **0** |

Row 1, Geography, left the table: every account that passes the exclusion rules is in Italy. Row 9 is the one row added, because a management software that already integrates Qomodo removes the technical gate.

## Where each row is read

| Row | Read from |
|---|---|
| Industry | the business category on Google Maps and the register of the professions, the dental and veterinary orders |
| Size | the team page of the site, LinkedIn headcount, the number of chairs, lifts or rooms the site shows |
| Their customers | the services and price pages: private care against conventions with insurers and funds |
| The role that opens the door | the team page and LinkedIn |
| The technographic tell | the site's "pagamenti", "finanziamenti" or "pagamento a rate" page, and the logos of PagoDIL, Compass, Findomestic or HeyLight on it |
| Momentum | Google Maps openings, the site's news, local press |
| Hiring into the function | Indeed, InfoJobs and LinkedIn jobs |
| Management software | the booking or quote links on the site, the software named in its job ads |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
