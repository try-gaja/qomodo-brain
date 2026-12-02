---
status: emergent
scope: company
description: "Qomodo voice evidence from 14 public sources"
last-reviewed: 2026-11-28
tags: [research, onboarding]
related: []
---

# Qomodo, voice from public sources

Fetched 2026-11-28, 14 sources. The site is Italian only, so every quote is Italian as written, with dashes inside quotes written as commas. The narrative scout's file (ad copy) did not exist in `01-research/` when this ran, so no ad copy is quoted here. The company's LinkedIn posts feed is not readable by any tool tried (the listing page is refused, one post URL is unsupported): only one company post excerpt and two founder posts were read.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Logo
- Wordmark "qomodo" in lowercase, white on a rounded blue tab whose lower right corner is cut and carries a small detached square; the pictogram is a rounded square with the same cut corner · observed · press kit Brand Overview.png, `Logo and Brand assets/Brand assets/Brand Overview.png`, inside https://drive.google.com/file/d/1IFiwguiqXqEAQaZ29L94-sbuNJQfpF5N/view?usp=drive_link
- Press kit ships three full logos (Blue, Bright, Dark) and three pictograms (Blue, Bright, Dark), each as SVG and PNG, plus the zip "Qomodo - Logo and Brand assets - 2025.zip" · observed · same press kit
- Logo file in the site header: https://cdn.prod.website-files.com/652ba4d84e7b1ba97dd3e42c/652ba8b2e4e95fb82f63d777_LOGO.svg (fills `#006BF4` and white) · observed · https://www.qomodo.me/
- Favicon https://cdn.prod.website-files.com/652ba4d84e7b1ba97dd3e42c/6533c64532e997a1c5663bf8_favicon.png · observed · https://www.qomodo.me/

Colours
- Press kit logo SVGs: Blue and Bright full logos use `#006bf4` with white; Dark full logo and Dark pictogram use `#11190c`; Blue pictogram `#006bf4`; Bright pictogram white · observed · press kit SVG files, URL above. The company prints no colour names, hex values or Pantone references in the kit files read.
- Webflow stylesheet https://cdn.prod.website-files.com/652ba4d84e7b1ba97dd3e42c/css/qomodo-wf.webflow.shared.6adcc1bff.min.css, hex values by frequency: `#fff` 26, `#333` 20, `#475467` 17, `#000` 14, `#d0d5dd` 12, `#006bf4` 12, `#003b91` 12, `#b4d5f5` 9, `#667085` 9, `#eff6ff` 8, `#222` 8, `#fafafa` 7, `#11190c` 7 · observed · stylesheet URL
- The same file defines tokens in `:root`: `--color-2:#006bf4`, `--color-5:#11190c`, `--color-6:#f3f1ee`, `--color-3:#f2f2f2`, `--color-1:#cac4b7`, `--color-4:#ffe4dd`, `--color-7:#ffe4dd`, `--color-8:#222357`, `--color-10:#ff5b5b`, `--qsky:#d7e9ff`, `--qpurple:#c3b5fd`, `--qpurplelight:#ddd6fe`, `--qpink:#fcceee`, `--qpinklight:#fbebf6`, `--qsand:#fef0c7` · observed · stylesheet URL
- Token usage counts: `var(--color-2)` 98, `var(--color-5)` 93, `var(--qsky)` 10, `var(--color-6)` 3, `var(--color-10)` 1 · observed · stylesheet URL
- Roles read from the files: text colour `#11190c` (`--color-5`, also the Dark logo); brand colour `#006bf4` (`--color-2`, also the logo fill), its darker state `#003b91` (12 uses, a hover or pressed state) and tint `#d7e9ff` (`--qsky`, used as the pale blue background; `#eff6ff` and `#e9f2ff` are further tints); light neutral `#f3f1ee` (`--color-6`, a warm grey, the tile background in the Brand Overview); muted grey `#667085` and `#475467`; red `#ff5b5b` (`--color-10`, used once); highlight: the brand blue itself is the emphasised word colour in the press kit poster ("Pagale in semplici rate!" and the "%" in "40%") · observed · stylesheet and Brand Overview.png
- Logo colour `#006BF4` equals the stylesheet token `#006bf4`; no difference to record · observed · logo SVG and stylesheet above
- Other colours the Brand Overview shows beside the blue and near-black: salmon (matches `--color-4` `#ffe4dd`), taupe (matches `--color-1` `#cac4b7`) and a periwinkle blue sky behind the street poster · observed · Brand Overview.png
- Branding-format scraper cross-check: not run, the 8 scraper calls went to the LinkedIn posts and profiles. Colours are read from files only.
- Design system: Webflow with a custom palette and a custom typeface; no public UI kit defaults found in the token block · observed · stylesheet URL

Typefaces
- Headings and body: "Degular Display" (Adobe Fonts, family `degular-display`), weights 400, 600, 700 in the Typekit kit https://use.typekit.net/uke1jbv.css · observed · https://www.qomodo.me/ (loaded by `Typekit.load()` with kit uke1jbv)
- Secondary: "Inter" weights 300, 400, 500, 600, 700, loaded by `WebFont.load({ google: { families: ["Inter:300,400,500,600,700"] } })` in the home HTML · observed · https://www.qomodo.me/
- Stylesheet counts: `font-family:Degular Display` 25, `var(--degular-semibold)` 8, `Inter,sans-serif` 9; weights 600 (52 uses), 500 (29), 400 (29), 700 (21), 300 (18) · observed · stylesheet URL
- Not found: which weight the company assigns to heading versus body; the press kit names no typeface.

Do and do not
- In the press kit poster "Le spese impreviste... Si ammorbidiscono. Pagale in semplici rate!" the first two lines are near-black on white and the last is brand blue · observed · Brand Overview.png
- Large numerals in white with the "%" sign in brand blue on the near-black tile (`#11190c`) · observed · Brand Overview.png
- The logo sits on brand blue (Bright version, white) and on the light warm grey (Blue version) and on near-black (Blue and Dark) · observed · Brand Overview.png
- Not found: a written do and do not list or a logo clear-space rule.

Voice principles (the company's own writing)
- "Rapido, limpido, Qomodo." · said · https://www.qomodo.me/ (the signature under the home headline, also in Gianluca Cocco's LinkedIn role text)
- "Ti sembra tutto troppo comodo per essere vero? E invece è proprio così" · said · https://www.qomodo.me/ (answers a doubt in the reader's voice, then answers it)
- "Basta estenuanti attese e imbarazzanti solleciti. Basta rischiosi scoperti e ricorrenti incertezze. Basta soluzioni che non funzionano, lente e macchinose." · said · https://www.qomodo.me/ (a run of short rejections)
- "Tu fai il tuo lavoro, noi pensiamo a farti incassare." · said · https://www.qomodo.me/ (second person singular, informal "tu", never "Lei")
- "2 soluzioni di pagamento, 0 problemi, 1 lieto fine." · said · https://www.qomodo.me/ (counting form, also on /per-le-tue-spese as "2 soluzioni di pagamento, 0 costi e interessi, 1 lieto fine.")
- "Qui si lavora sul serio perché si vuole crescere sul serio." · said · https://www.qomodo.me/lavora-con-noi
- "Ti garantiamo" and "Non ti garantiamo" as two headings: "Non ti garantiamo un posto di lavoro comodo dove riposare le stanche membra." (reworded here from the page's "Un posto di lavoro comodo dove riposare le stanche membra") · said · https://www.qomodo.me/lavora-con-noi
- Instagram bio: "Ti spieghiamo il business, ma senza sbatti" · said · https://www.instagram.com/qomodo_pay/ (search excerpt; colloquial register on this surface only)
- Reel captions open with "Mettiti Qomodo," then the subject, for example "Mettiti Qomodo, ti spieghiamo tutto quello che c'è da sapere sul Pay By Link in pochissimi secondi" · said · https://www.instagram.com/reel/DQrFTfVjfpL/ (search excerpt)
- A word play on the brand name is the recurring device: "un mondo più Qomodo", "Portiamo le imprese in un mondo più Qomodo", "Entra in Qomodo", "Mettiti Qomodo", "Attiva Qomodo" · said · https://www.qomodo.me/chi-e-qomodo and https://www.qomodo.me/
- Founders write first person plural and plain: "It hasn't always been easy, building a company means facing challenges and mistakes head-on." (reworded from the post's typographic apostrophes and dash) and "As usual, we are just getting started! GO" · said · https://www.linkedin.com/posts/gae-de-maio_super-proud-to-share-an-exciting-news-qomodo-activity-7287510467042824193-Ay2I
- Founders' LinkedIn language is English for funding news, with Italian for the company page: the two founder posts read are English, the company post excerpt and the site are Italian · observed · URLs above and https://it.linkedin.com/posts/qomodofintech_artigiani-e-piccole-imprese-hanno-costruito-activity-7517867935516782592-OpFT
- Values the About page names as five: "Prosperità", "Sicurezza", "Sostenibilità", "Futuro", "Umanità", each one sentence; "Qomodo è il sistema digitale 100% reale, fatto da persone per le persone" · said · https://www.qomodo.me/chi-e-qomodo
- Blog articles address the merchant as "tu" and answer objections in headings with a quoted doubt then a verdict: "E se il cliente non paga? Chi si prende il rischio?", "Offrire il pagamento a rate complica la gestione? No, la semplifica.", "Il pagamento a rate non cambia nulla? Cambia eccome." · said · https://www.qomodo.me/blog/pagare-palestra-a-rate-5-false-convinzioni-che-ti-stanno-facendo-perdere-iscritti-e-soldi
- Cocco's CEO quote on the About page is in the first person with "Ritengo la nostra missione più rilevante, perché vogliamo creare un mondo in cui le persone possano accedere serenamente alle spese più importanti" · said · https://www.qomodo.me/chi-e-qomodo

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

Main tagline and public phrase
- Main tagline: "Manda il conto e incassa subito. Rapido, limpido, Qomodo." (home h1) · said · https://www.qomodo.me/
- Home page title: "Qomodo: Incassa subito, mentre i tuoi clienti pagano a rate" · said · https://www.qomodo.me/ (search result title, https://www.qomodo.me/)
- Instagram bio: "Incassa subito, mentre i tuoi clienti pagano a rate." · said · https://www.instagram.com/qomodo_pay/
- LinkedIn company tagline: "Incassa Subito, Mentre I Tuoi Clienti Pagano a Rate." and about line "siamo una piattaforma di pagamento pensata per le aziende fisiche che vogliono crescere, fidelizzare i clienti e aumentare il fatturato." · said · https://www.linkedin.com/company/qomodofintech
- Public phrase in the footer and h2: "Qomodo è il sistema di pagamento digitale per un business 100% reale." · said · https://www.qomodo.me/
- Cocco's LinkedIn role line closes: "Rapido, limpido, Qomodo, per chi vende e per chi acquista!" · said · https://www.linkedin.com/in/gianluca-cocco-32348331

Website headlines (heading, then the line under it)
- Home: "Manda il conto e incassa subito. Rapido, limpido, Qomodo." under it "Qomodo ti paga subito, i tuoi clienti pagano a rate senza interessi." · said · https://www.qomodo.me/
- Home sections: "Tu fai il tuo lavoro, noi pensiamo a farti incassare." · "Semplifica i pagamenti, moltiplica i guadagni." · "2 soluzioni di pagamento, 0 problemi, 1 lieto fine." · "Cambia il tuo business in poche ore, per sempre." with four h3 "Attivazione in 48 ore", "Assistenza 24/7", "Convenienza e trasparenza", "Benefici ora e per sempre" · "Oltre 3500 esercenti stanno già crescendo con Qomodo." · "Accetta tutti i sistemi di pagamento comuni" · "La comodità non è mai stata così solida." · "I migliori fondi e angel internazionali credono in un mondo più Qomodo." · "Pronto a incassare senza pensieri?" · "Hai qualche domanda?" · said · https://www.qomodo.me/
- Paga a Rate: "Il tuo cliente paga a rate. Tu incassi subito." · "Pensato per chi lavora in negozio, non per e-commerce." · "Scopri quanto è comodo pagare a rate con Qomodo!" · "Oltre 3500 aziende stanno già crescendo con Qomodo." (the home says "esercenti", this page says "aziende") · said · https://www.qomodo.me/paga-a-rate
- Paga Ora: "Accetta pagamenti immediati senza sorprese a fine mese." · "Il pagamento più semplice che puoi offrire ai tuo clienti." (typo "ai tuo" on the page) · "Il tuo POS attuale fa una cosa. Qomodo le fa tutte." · "Integrato con Qomodo. Non un prodotto in più." · "Tutto quello che ti serve sapere prima di iniziare." · "Tre motivi per avere Paga Ora." with "2 anni" and "0,95%" as figures · closing "Pronto a incassare senza problemi? Attiva Qomodo in autonomia, senza aspettare e senza chiamare nessuno. In 48 ore hai il Qomodo POS e puoi già accettare pagamenti immediati con qualsiasi carta." · said · https://www.qomodo.me/paga-ora
- Per le tue Spese (consumers): "Acquista subito, paga con Qomodo." · "2 soluzioni di pagamento, 0 costi e interessi, 1 lieto fine." · closing "Hai un'azienda? Inizia a lavorare con Qomodo!" · said · https://www.qomodo.me/per-le-tue-spese
- Chi è Qomodo: "Portiamo le imprese in un mondo più Qomodo." under it "La forza rivoluzionaria della comodità per il benessere delle persone." · "Coltiviamo la serenità per alimentare il successo." · "L'evoluzione digitale per una rivoluzione reale." · "Una rete di relazioni su cui costruire valore." · said · https://www.qomodo.me/chi-e-qomodo
- Lavora con noi: "Una squadra di talenti in cui crescere il tuo." under it "Cambia insieme a noi la storia dei sistemi di pagamento: miglioriamo la qualità della vita, ridefinendo le possibilità di spesa per i servizi che contano." · said · https://www.qomodo.me/lavora-con-noi
- Blog: "Risorse e Approfondimenti" · said · https://www.qomodo.me/blog
- Press: the press page's own lead sentence is quoted in the company file · said · https://www.qomodo.me/press
- Pricing page: Not found, no route; the commission is in the contract (company file).

Ad copy: not read here, the narrative scout's file was not yet in `01-research/`.

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What the company page and the founders publish (readable sample only)
- Company page post, current: "Artigiani e piccole imprese hanno costruito ..." about an agreement with CNA Roma: "Dare ai clienti la possibilità di pagare a rate e incassare senza complicazioni. Da qui l'accordo tra Qomodo e Cna di Roma: gli associati potranno attivare il pagamento a rate Qomodo a condizioni dedicate. Grazie a CNA Roma ..." · said · https://it.linkedin.com/posts/qomodofintech_artigiani-e-piccole-imprese-hanno-costruito-activity-7517867935516782592-OpFT (search excerpt, body not read; the post's activity id is the 2026 range, date not shown)
- Gaetano de Maio, 2025-01-21, the Series A post in English: funding with thanks to named investors, then "Reflecting on 2024" in five labelled lines "Sales", "Growth", "Ops", "Team", "New products" with "We quintupled the number of offline merchants we serve", closing "As usual, we are just getting started! GO" and signed "Gianluca Cocco" in the page text, which is how the post reads on the page; 353 reactions, 61 comments · said · https://www.linkedin.com/posts/gae-de-maio_super-proud-to-share-an-exciting-news-qomodo-activity-7287510467042824193-Ay2I
- Gianluca Cocco, 2025-01-31, "One week after the announcement of Qomodo Series A..." thanks the team, tagging eleven named colleagues, "we're over 60+ people", the investors by name, the return to Italy in 2022, and the line "(we will be again way less active on socials, I promise)"; links to an English and an Italian press release; 237 reactions, 37 comments · said · https://www.linkedin.com/posts/gianluca-cocco-32348331_one-week-after-the-announcement-of-qomodo-activity-7290979689899188225-c14f
- Other Cocco posts found by search, excerpts only: "New role: Co-founder & CEO at Qomodo!" (2023-11, the pre-seed announcement era, URL id 7127623421659594752); "#Qomodo presente al #Salonedeipagamenti 2023 ... workshop 'I pagamenti on the road'" (a conference appearance, 2023-11) · said · https://www.linkedin.com/posts/gianluca-cocco-32348331_new-role-co-founder-ceo-at-qomodo-activity-7127623421659594752-s_qw and https://www.linkedin.com/posts/gianluca-cocco-32348331_qomodo-salonedeipagamenti-pagamento-activity-7133050655237189632-ND1c
- Both founders' funding posts were reshared or answered by investors and team members (third party posts: Ubaldo Mafrici, Michele Conte, Aurelio Mezzotero, Giuseppe Lacerenza) · reported · search results for the two founders, linkedin.com URLs above
- Cocco's own admission about cadence: "we will be again way less active on socials, I promise" and a commenter on de Maio's post: "Finalmente un po' di social medias!!" · said / reported · the two post URLs above
- Whether the company page writes or only reshares: the one company post found is the company's own text ("Grazie a CNA Roma"), so it writes · observed · URL above. The feed itself could not be read.

Subjects that recur (from the site, the blog and the posts read; counts are of what was readable, not of the full feed)
- The blog's 105 URLs in the sitemap are grouped by the site's own categories: Aziende, Pagamenti, Consumatori, with sector tags Agenzie Viaggio, Palestre, Dentisti, Veterinari, Centri Bellezza · observed · https://www.qomodo.me/blog and https://www.qomodo.me/sitemap.xml (105 `/blog/` URLs, 2 `/guide/` URLs)
- The 18 articles listed on the blog index are: 5 on gyms (SSD, lead generation, five false beliefs about paying a gym in instalments, and others), 3 on dentistry marketing, 3 on beauty centres, 3 on travel agencies, 3 on veterinary topics and 3 on payments and BNPL ("Compra ora, paga dopo (BNPL): cos'è e come funziona in Italia", "Finanziamento in negozio vs BNPL: quale soluzione offrire ai clienti?", "Guida per esercenti: come offrire il pagamento a rate ai tuoi clienti"); the three groups are sector know-how for the merchant, the BNPL mechanism, and consumer buying advice · observed · https://www.qomodo.me/blog
- Press releases by theme: funding (2023-11-07, 2025-01-21), partnerships (Mastercard 2023-11-23, Smart Vet 2024-01-10, System Data Group 2024-02-20, Rapidoo 2024-03-13, Associazione Italiana Odontoiatri 2024-04-24, Worldline 2025-04-07), sector launches (dentistry 2024-03-20, fitness 2024-05-13, beauty 2024-06-12), market commentary ("Caro vita: l'aumento dei costi colpisce anche le cure per gli animali domestici", 2024-04-08) · said · https://www.qomodo.me/press (17 listed items)
- Recurring claims across surfaces: instalments "senza interessi", the merchant "incassa subito", activation "in 48 ore", "Assistenza 24/7", trial "Prova gratuita di 30 giorni" · said · https://www.qomodo.me/ and https://www.qomodo.me/blog

Who publishes, and as what
- Gaetano de Maio (COO), 9,404 followers at 2025-01-21: speaks as himself and for the company in the same post, writing the operating reading of a year in five functions (Sales, Growth, Ops, Team, New products) · said · de Maio post URL above
- Gianluca Cocco (CEO), 21,709 followers at 2025-01-31: speaks as himself, thanks people by name, talks about the Italian ecosystem and his return in 2022 · said · Cocco post URL above
- Blog authors named per article: Marco Zogno (gyms, travel, payments), Annalisa Curcu (beauty, dental marketing), Alessandra Grohovaz (dental marketing), Niccolò Buongiorno and Alessandro Pigantelli (veterinary) · observed · https://www.qomodo.me/blog
- The company page is the third publisher: "Post di Qomodo" for the CNA Roma agreement · observed · LinkedIn URL above
- Roles the company's own records name: a Merchant Risk Manager (Nicole Strambelli), a Responsabile AML/Compliance and DPO (Omar Tavana), Enterprise Sales Manager, Key Account Manager, Customer Specialist, Revenue Operations, back-end engineers in credit risk, plus the two founders · observed · linkedin.com profile search results, e.g. https://it.linkedin.com/in/nicole-strambelli-4259841a0 and https://it.linkedin.com/in/omar-tavana-8117737a
- Cocco's podcast and YouTube presence beyond the site: see the company file for the Made IT podcast and StartupItalia interview · said · company file
- YouTube: a video titled "Qomodo Pagamento lato cliente" exists at https://www.youtube.com/watch?v=OKpHgx7eKm8 (search excerpt); the channel URL https://www.youtube.com/@Qomodopay/featured returned 404, so the channel's videos and cadence were not read · observed

Not found: the company page's post feed and its dates, any founder post other than the two read and the search excerpts, a newsletter, the YouTube channel's contents, Facebook content

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Recurring angles inside the three groups, read from the headings and article titles above, not from a counted feed
- Problem family (the merchant waiting for money and the buyer facing an unplanned expense): "Basta estenuanti attese e imbarazzanti solleciti." · "Tutti noi ci troviamo di fronte a spese importanti, spesso impreviste" · "Caro vita: l'aumento dei costi colpisce anche le cure per gli animali domestici" · said · https://www.qomodo.me/ , https://www.qomodo.me/chi-e-qomodo , https://www.qomodo.me/press
- Offer family (how the product works and what it changes for the merchant): "Il cliente paga a rate. Tu incassi subito." · "Attivazione in 48 ore" · "Il tuo POS attuale fa una cosa. Qomodo le fa tutte." · "Pagare la palestra a rate: 5 false convinzioni che ti stanno facendo perdere iscritti (e soldi)" · "Finanziamento in negozio vs BNPL" · said · https://www.qomodo.me/paga-a-rate , https://www.qomodo.me/paga-ora , https://www.qomodo.me/blog
- People and proof family (who is behind it and who backs it): "Siamo una realtà solida e forte nata a Milano dall'esperienza di due imprenditori italiani" · the investor carousel on the About page · the Series A posts thanking named investors and 60+ staff · "Oltre 3500 esercenti stanno già crescendo con Qomodo." · said · https://www.qomodo.me/chi-e-qomodo and the founder posts above
- Three argument patterns inside the blog: a sector how-to (open a gym or a beauty centre, costs and requirements), an objection answered with a verdict (the five false beliefs), a comparison (loan in store against BNPL) · observed · https://www.qomodo.me/blog
- Proposal, not observed: an engineer or risk person would write about how credit risk is scored and what broke, the sales team about the conversations with dentists and body shops, and the founders about the decisions, in the order the roles above exist. This is a reading for `brain-fill`, not a company statement.

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

What each surface asks the reader to do
- Home: "Attiva Qomodo" (header and several sections), "Scopri Paga a Rate", "Scopri Paga Ora", "Inizia Ora", "Entra in Qomodo", "Leggi le Risposte", "Richiedi Accesso", "Accedi", plus "Trustpilot" · said · https://www.qomodo.me/
- Paga Ora: "Attiva Qomodo ora" and "Attiva Qomodo in autonomia, senza aspettare e senza chiamare nessuno" · said · https://www.qomodo.me/paga-ora
- Paga a Rate: "Attiva Qomodo" and "Contattaci adesso, ti accompagniamo passo passo." · said · https://www.qomodo.me/paga-a-rate
- Consumer page: "Hai un'azienda? Inizia a lavorare con Qomodo!" (a consumer is sent to the merchant offer) · said · https://www.qomodo.me/per-le-tue-spese
- Blog, article end: "Scarica la guida" in the middle, and at the end "Unisciti a oltre 2.500 aziende che crescono con Qomodo", a block listing "Prova gratuita di 30 giorni", "Onboarding personalizzato", "Accesso a tutte le funzionalità della versione Pro", with two buttons "Attiva Qomodo" and "Richiedi una demo" · said · https://www.qomodo.me/blog/pagare-palestra-a-rate-5-false-convinzioni-che-ti-stanno-facendo-perdere-iscritti-e-soldi
- Same action under two verbs: "Attiva Qomodo" (sign up) next to "Richiedi Accesso" (request access) in the header, and "Attiva Qomodo" next to "Richiedi una demo" on the blog · observed · https://www.qomodo.me/ and the blog URL above
- Count inconsistency between surfaces: "Oltre 3500" (home, 2026), "Oltre 2.500 aziende" (blog CTA block) · said · URLs above
- Careers: "Entra nel nostro team", "Vedi le posizioni aperte"; the CEO's comment on the Series A post pointed to the Workable page https://apply.workable.com/qomodo/ · said / reported · https://www.qomodo.me/lavora-con-noi and the Cocco post comments
- Founders' funding posts ask nothing of the reader; the CEO's one carries two links to the press releases (English and Italian) · said · Cocco post URL above
- Company page CNA Roma post asks the associates to activate the instalment payment "a condizioni dedicate" · said · LinkedIn URL above

What the company gives away
- Merchant: a 30 day free trial with onboarding ("Prova gratuita di 30 giorni"), "Nessun costo di attivazione" on Paga Ora, the downloadable guides: a guide on BNPL for dentists (`/guide/guida-bnpl-per-dentisti-aumenta-il-fatturato-e-offri-cure-piu-accessibili`) and a second `/guide/` URL, and the "Scarica la guida" button in articles · said · https://www.qomodo.me/blog , https://www.qomodo.me/paga-ora and the sitemap
- Press room: 17 downloadable press releases and a press kit zip with logos, brand images and founder photographs (about 157 MB) · said · https://www.qomodo.me/press
- Public documents: ISO 9001 and ISO 27001 certificates on the trust centre (company file) · said · https://qomodo.trust.complaion.com
- Not found: a newsletter, a webinar, a calculator open to the public (the commission calculator is behind a login, company file).

Rhythm
- Blog: 105 `/blog/` URLs, sitemap `lastmod` 2025-12-15 for the bulk (a migration or batch publish, two timestamps 10:06 and 10:25 that day), one on 2025-12-18; article dates shown on the index are 2025-12-15 for almost all and 2025-06-17 for two veterinary articles, so the dates reflect an import and not a posting cadence · observed · https://www.qomodo.me/sitemap.xml and https://www.qomodo.me/blog
- Press releases: 17 items between 2023-11-07 and 2025-04-07, the densest run 2024-01-10 to 2024-06-12 (eight releases in about five months, one per sector or partner) · observed · https://www.qomodo.me/press
- Founder LinkedIn posts found: 2023-11 (two), 2025-01-21, 2025-01-31; both founders say they post rarely · observed / said · URLs above
- Series: the sector press releases (veterinary, automotive, dentistry, fitness, beauty) and sector blog categories look like a series by vertical · observed · press and blog URLs above

## What repeats and what differs
- The sentence "Qomodo è il sistema di pagamento digitale per un business 100% reale." appears word for word on the home page and in the About page copy ("il sistema digitale 100% reale") · observed · https://www.qomodo.me/ and https://www.qomodo.me/chi-e-qomodo
- The home tagline's second half, "Incassa subito, mentre i tuoi clienti pagano a rate", repeats on LinkedIn, Instagram and the home title · observed · URLs above
- The merchant count is worded as "esercenti" on the home and "aziende" on the product page and blog, and 3500 against 2.500 · observed · URLs above
- LinkedIn, the founder posts and the Series A press release use "BNPL" and English words; the site uses "pagamento a rate", "Paga a Rate" and "Buy Now Pay Later" only in blog titles · observed · URLs above

## Conflicts
- Merchant count: "Oltre 3500 esercenti" ("https://www.qomodo.me/") against "oltre 2.500 aziende" (blog CTA block, https://www.qomodo.me/blog/pagare-palestra-a-rate-5-false-convinzioni-che-ti-stanno-facendo-perdere-iscritti-e-soldi) and "5,000+ merchants" (de Maio, https://www.linkedin.com/in/gae-de-maio).
- Team size: "we're over 60+ people" (Cocco post, 2025-01-31) against "un team di 50 persone" (Series A release, 2025-01-21, company file) and "11-50" and "85" on the LinkedIn record (company file); a month apart for the first two.
- Copyright line: "© Copyright 2024 Qomodo S.R.L." in the footer of a page rendered in 2026, a stale year on the site · observed · https://www.qomodo.me/blog/pagare-palestra-a-rate-5-false-convinzioni-che-ti-stanno-facendo-perdere-iscritti-e-soldi

## Outside the checklist
- Paga Ora price points: "0,95%" commission and "2 anni" as headline figures · said · https://www.qomodo.me/paga-ora · offer (pricing)
- "Attivazione in 48 ore" and "Assistenza 24/7" as the home's four benefit headings · said · https://www.qomodo.me/ · offer (differentiators)
- Careers culture: all hands every quarter, company update every 2 months, monthly retrospectives, developers remote with 3 days in Milan every 2 months, others advised 3 days a week in the Milan office, San Sepolcro · said · https://www.qomodo.me/lavora-con-noi · company (culture)
- Five values Prosperità, Sicurezza, Sostenibilità, Futuro, Umanità with a sentence each · said · https://www.qomodo.me/chi-e-qomodo · company (values)
- Product comparison table "POS tradizionale" against "Qomodo POS" · said · https://www.qomodo.me/paga-ora · competitors or offer
- Integrations footer links "Integrazione per Gestionali" and "Diventa Partner" · observed · https://www.qomodo.me/ · offer or audience
- Instagram reels about Pay By Link and the importance of several payment methods (October to November 2025 by the id range, date not shown) · said · https://www.instagram.com/reel/DQrFTfVjfpL/ and https://www.instagram.com/reel/DQZDzGSDazy/ · content formats
- Third party Qomodo pages: smallpay.it integration article · reported · https://www.smallpay.it/qomodo-la-soluzione-buy-now-pay-later-italiana-integrata-alla-piattaforma-smallpay/ · company or competitors; Missionline article · reported · https://www.missionline.it/qomodo-raccoglie-345-milioni-di-euro-tra-gli-investitori-anche-gli-agnelli/
- Press kit contents beyond the logos: a Company profile PDF, founder portraits (11 photos) and team portraits (3 photos), brand images (iPad product, merchant dashboard, UI on phone, "3 solutions" in English and Italian, a hand holding a phone with the logo) · observed · press kit zip, URL above · assets
- Brand imagery: isometric stacks of euro coins labelled "RATA 1" to "RATA 4", a megaphone with coins, photographs of a mechanic, a vet nurse and a dog pictogram; a street poster "Le rate... Morbide morbide. Acquista ora, Paga dopo!" and a button "Rateizza" · observed · Brand Overview.png · visual system
- Poster lines in the Brand Overview: "Le spese impreviste... Si ammorbidiscono. Pagale in semplici rate!" and "Benvenuti in qomodo.me" · said · Brand Overview.png · hooks

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.qomodo.me/ | curl | 146967 | yes |
| https://cdn.prod.website-files.com/652ba4d84e7b1ba97dd3e42c/css/qomodo-wf.webflow.shared.6adcc1bff.min.css | curl | 215162 | yes |
| https://cdn.prod.website-files.com/652ba4d84e7b1ba97dd3e42c/652ba8b2e4e95fb82f63d777_LOGO.svg | curl | 6822 | yes |
| https://use.typekit.net/uke1jbv.css | curl | not counted | yes |
| https://www.qomodo.me/press, /chi-e-qomodo, /paga-a-rate, /paga-ora, /per-le-tue-spese, /blog, /lavora-con-noi, /faq, one blog article, /sitemap.xml | curl | 12 files, 42100 to 123196 each | yes |
| https://drive.google.com/file/d/1IFiwguiqXqEAQaZ29L94-sbuNJQfpF5N/view?usp=drive_link (press kit zip, 157486515 bytes, 38 files, 1 download) | curl | n/a | yes, logos and Brand Overview.png read |
| https://www.linkedin.com/in/gae-de-maio and the post 7287510467042824193 | firecrawl_scrape | 2 calls | yes |
| https://www.linkedin.com/in/gianluca-cocco-32348331 and the post 7290979689899188225 | firecrawl_scrape | 2 calls | yes |
| https://www.linkedin.com/company/qomodofintech | firecrawl_scrape | 1 call, a data record with no posts | yes, no posts |
| https://www.linkedin.com/company/qomodofintech/posts/ | firecrawl_scrape | 0 | failed, "does not serve this URL" |
| https://www.youtube.com/@Qomodopay/featured | firecrawl_scrape | 0 | failed, 404 |
| https://it.linkedin.com/posts/qomodofintech_artigiani-e-piccole-imprese-hanno-costruito-activity-7517867935516782592-OpFT | firecrawl_scrape | 0 | failed, "not currently supported" |
| LinkedIn and YouTube and Instagram excerpts | firecrawl_search | 5 calls | excerpts only |
