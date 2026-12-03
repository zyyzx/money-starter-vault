# Working on this guide

Rules for anyone editing the guide, including an AI assistant asked to help maintain it. (The file `CLAUDE.md` is different: it is written for the assistant helping a *reader* work through the guide.)

## Never commit personal data

- No real names, balances, account or card numbers (not even the last four), addresses, employers or screenshots of real accounts.
- Everything in `Examples/` is invented. Banks other than the hub provider have made-up names.
- `My Money/` is ignored by git. Check `git status` before every commit and confirm nothing from it is staged.

## Facts need a source

- No limit, rate, fee, fund name, ticker, product feature or app requirement is written from memory. Check the primary source (IRS, CFPB, FTC, the provider's own page, the Bogleheads wiki) and cite it under **Sources** at the foot of the chapter.
- Update the chapter's `last_checked` date when you re-verify it.
- Figures that change every year live only in `Guide/Numbers that change every year.md`. Chapters link to that note and do not repeat the figure.

## Follow Bogleheads, in our own words

- The order of steps and the investing approach follow the Bogleheads wiki. Link to the page a chapter rests on.
- Do not copy wiki text. Explain it fresh, in plain language.

## Write for a beginner

- Short sentences. Everyday words. Define a term the first time it appears and add it to the Glossary.
- One action per numbered step. Say what the reader will see on screen.
- Every core chapter keeps the same sections, in the same order: Why it matters, By hand, With Claude, In your tracker, Common mistakes, Done when, Sources.

## No conflicts of interest

- One referral link only: the author's Rakuten link in chapter 02, labeled as a referral link where it appears. No other affiliate or referral links, and no paid mentions.
- Name at least one alternative wherever a product is named, including a free one where it exists.

## Keep it working without add-ons

- Only Obsidian's built-in features (Bases, Templates, Properties). No community plugins.
- If you change a field name, change it in the template, both `.base` files, `Money Hub.md` and the examples together.
