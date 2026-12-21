# ruhesh — redesign MVP draft

Homepage design draft for [ruhesh.kg](https://ruhesh.kg), the only dedicated Kyrgyz-language literary portal, with ~300K monthly readers.

**Live draft:** [English](https://ohsezim.github.io/media-website-draft/) · [Kyrgyz](https://ohsezim.github.io/media-website-draft/ky.html)

**Status:** design draft ready, development in progress. Next: community section scenarios and draft, then production.

---

## Context

ruhesh is the only dedicated Kyrgyz-language literary portal, and therefore the largest. It was founded by Olzhobai Shakir, a Kyrgyz writer and public figure, who is still its editor-in-chief. ~300K people a month come to read classic and modern Kyrgyz literature, essays and columns. Almost all of this traffic is organic, built on the author's name and reputation, not on paid acquisition. The ruhesh family also includes two other products: **KuimaKulak**, an audiobook app, and **Kitep Oku**, an e-reading website.

## Problem

The current site works as a read-only archive:

- no registration and no user profiles
- no way to like, comment on or save articles
- no authorship: readers cannot publish their own work
- no community where writers can share drafts and get feedback
- no defined monetization
- the child products get almost no traffic from the main site, which has 300K readers

Already in place: analytics and SEO fields in the admin panel.

**Mission:** preserve and scale Olzhobai Shakir's legacy by turning a one-author archive into a living home for Kyrgyz literature.

**Opportunity:** turn passive readers into a registered, engaged audience and a pipeline of new authors. There is no comparable platform in Kyrgyz. Today, Kyrgyz writers publish in social media groups, with no editorial selection and no lasting home for their work.

**Long-term vision:** a Patreon-style platform for Kyrgyz writers. Readers donate to and subscribe to the authors they follow, and the money goes to the authors; ruhesh keeps a small platform commission. The MVP lays the groundwork: registration, author profiles and the first paid-subscription tests.

## Research

**Kyrgyzstan:** no direct competitor among Kyrgyz-language websites. The real competition is OK, Facebook, Telegram and Instagram groups where authors post for free, without moderation.

**Regional and CIS benchmarks**, grouped by what we took from each:

| Benchmark | What we took |
|---|---|
| Snob | Editorial content plus member blogs; an "Editor's choice" badge that stays on the author's profile; reader voting on an editor-made shortlist |
| T—Zh (T-Journal) | Pre-moderation with a public review deadline; prompts that help newcomers write; a path from reader to paid author |
| Habr | Sandbox: a newcomer's posts are reviewed until the author is trusted to publish directly |
| vc.ru | Feed tabs: curated / new / my feed |
| Pikabu | Like counts hidden at first, so new authors aren't judged by an early zero |
| Dzen | A "new author" showcase card in the feed |
| Author.Today | Works and author blogs on one platform; a policy on AI-generated texts |
| Adebiportal.kz, Ziyouz | Author pages (bio + works); navigation by era and genre |
| Literaturnaya Gazeta, Gorky, Ernest Journal | Newspaper-style layout: two typefaces, columns, typography over imagery |

## Key product decisions

1. **The homepage stays editorial, and the community gets its own section.** Ruhesh's value is curation by a recognised writer. Open publishing on the homepage would turn it into another social media feed. Community posts reach the homepage only through editorial selection (the Snob model).
2. **Newspaper-style layout.** Text is the product, so the design is mostly typography: two typefaces (PT Serif and PT Sans, checked for the Kyrgyz letters ң, ө, ү), a column grid, few images. It is cheap to build, fast to load and fits literature.
3. **Two-tier access.** Readers register to like, comment and save. Becoming an author is a separate step: they accept the author rules, and their first posts go through pre-moderation (the Habr and T—Zh model). This protects the moderator's time and the brand.
4. **"Our projects" block.** KuimaKulak and Kitep Oku are cross-promoted to the 300K existing readers, with links tagged so each click can be counted.
5. **Consent first.** Registration, privacy and cookie consent follow Kyrgyzstan's Digital Code (2025): data-processing consent is separate from the terms of use, and GA4 and Microsoft Clarity load only after the user agrees.
6. **Soft logo refresh, not a rebrand.** The original meaning is kept: *ruhesh* means spiritual enrichment, and the ant stands for labour. The mark is simplified to work at small sizes, in an emerald palette. Profile icons use a stamp style, and authors get a filled green stamp, so authorship shows wherever their avatar appears.
7. **Technical SEO built into the stack.** With 300K monthly readers, almost all of them from search, the migration must not lose search traffic. That is why we chose static generation, admin SEO fields and 301 redirects from the old URLs.

## Success metrics

**North Star:** monthly engaged registered users, meaning logged-in users who like, comment, save or publish at least once a month.

| Metric | Definition | 3-month target | 6-month target |
|---|---|---|---|
| Registrations | New accounts / MAU | 1% of MAU (~3,000) | 2% cumulative (~6,000) |
| Child-product clicks | Clicks to KuimaKulak and Kitep Oku / MAU | 0.5% (~1,500/mo) | 1% (~3,000/mo) |
| Active authors | Authors with ≥1 published post per month | 20 | 50 |
| Engagement rate | (likes + comments + saves) / article views by logged-in users | set a baseline in month 1 | +20% vs baseline |
| Paid subscriptions | Paid subscribers / registered users | test running, 1% | 2% |
| Author support (later) | Readers who donate to or subscribe to an author / registered users | — | first test with 1–3 authors |

**Guardrail:** organic search sessions after the migration stay at no less than 95% of the pre-launch baseline.

The targets are starting hypotheses. They will be recalibrated once the first 4–6 weeks of data are in.

## Team

**Sezim Baialy — Product Lead** (product and growth)
Competitor research and benchmarks, product scope and MVP definition, UX and homepage structure, the community model, monetization design and testing, success metrics and analytics setup, logo refresh, legal documents for registration.

**Evr Olzhobai — Backend Engineer**
Migration of the existing data and a new fully asynchronous backend built for performance: FastAPI and SQLAlchemy 2.0 (async). The frontend uses Astro, a static site generator: static pages are easier to optimise for SEO, and because pages are served pre-built, server load drops and the site gets faster.

**Olzhobai Shakir — Founder and editor-in-chief**
Content and moderation.

## Files

- `index.html` — English version
- `ky.html` — Kyrgyz version

Content is taken from ruhesh.kg. Items marked «sample» are example content. Internal links are placeholders. The illustrations are placeholders by a third-party artist and will be replaced before production.
