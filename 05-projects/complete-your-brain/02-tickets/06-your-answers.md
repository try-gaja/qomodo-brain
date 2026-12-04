---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the merchant count above 3,500 today, or nearer the 5,000 on Gaetano De Maio's profile?
- [ ] Is the team about 85 people, as LinkedIn's records suggest, rather than the 50 of 2025-01?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Was Qomodo founded in 2023, as the press kit says, rather than in July 2022?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is the Paga Ora monthly fee 9 EUR below the threshold, as one Meta ad shows?
- [ ] Is the Paga Ora card fee from 0.95%, as the site says, rather than the ads' 0.45%?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the Paga a Rate commission one percentage per contract, whatever the number of instalments?

### [[02-wiki/01-product-marketing/01-context/05-product/product-features.md]]

- [ ] Are 2 to 12 instalments the current range, rather than the consumer page's 4?
- [ ] Is the merchant paid within three working days of the invoice, as the FAQ says?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do dental practices, vet clinics and garages bring most of your merchants today?
- [ ] Is Gruppo Animalia a customer across its clinics, as its payments page says?

### [[01-foundations/02-audience/02-segments/03-the-package-paid-all-at-once.md]]

- [ ] Do gyms and beauty centres buy Qomodo today, or is this segment still to prove?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is a typical bill under 300 EUR too small for Paga a Rate to pay off?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is a financing page on the merchant's own site your strongest sign of a fit?

### [[02-wiki/01-product-marketing/01-context/02-personas/owner/profile.md]]

- [ ] Practice or shop owner is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/front-office-lead/profile.md]]

- [ ] Front-office lead is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/network-administrative-head/profile.md]]

- [ ] Network administrative head is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Does any competitor send the request with the quote and approve it before the work?
- [ ] Does Qomodo already run the credit checks decree 212/2025 asks of third-party instalments?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are PagoDIL, Alma and Satispay the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
