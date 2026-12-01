# Fact-check log

Open items to settle before the guide goes public. Remove a line when it is confirmed against a primary source and the chapter is updated.

Last full pass: 2026-12-01.

## Could not be opened live

- **Bogleheads wiki links (every chapter).** The site sits behind a bot check, so the pages were read from archived copies (snapshots from 2025-08-04 and 2026-01-03). Open each link once in a normal browser and confirm it loads.
- **studentaid.gov** timed out. Chapter 07 says refinancing a federal student loan with a private lender gives up federal protections. Confirm on studentaid.gov and link the exact page.
- **Fidelity fund pages** are script-rendered and would not load. Fees in chapter 10 come from SEC-filed prospectuses and a Fidelity quarterly PDF. Confirm each ticker and fee on its fidelity.com fund page.

## Stated without a confirmed source

- **Chapter 09:** the tax break on a traditional IRA shrinks above a certain income if you have a workplace plan. Find the IRS page and link it.
- **Chapter 09:** the deadline for contributing for a given year is deliberately left out. The IRS limits page did not state it. Add it once sourced.
- **Chapter 07:** the two payoff orders (highest rate first, smallest balance first). No CFPB page on this was found. Add a source or keep it as plain arithmetic.
- **Chapters 09 and 10:** the on-screen steps for opening an IRA and buying a fund at Fidelity are described in general terms. Replace with the exact steps seen in the dry run.
- **Numbers note:** the extra HSA amount at 55 is taken from Publication 969 for 2025. It is fixed by law, but confirm when the 2026 edition appears.
- **Numbers note:** the Free File income limit was read from a page that names no tax year. Re-check in January.

- **Chapter 01:** the download addresses (claude.ai/download, obsidian.md) and the names of the controls in the Code tab. Confirm on screen in the dry run.
- **Chapter 02:** "a freeze does not affect your existing cards or your credit score". Confirm the sentence on the FTC freeze page. Also confirm the authenticator apps named.
- **The six checklists** (Credit, Insurance, Taxes, Just in case, Big goals, Where to go next) are written as general principles and have not been checked line by line. Items to source: IdentityTheft.gov, the IRS Tax Withholding Estimator, "filing late costs more than paying late", how long to keep returns, direct rollovers, 529 plans, and the five-year rule of thumb for stocks.
- **Chapters 04 and 05** are first drafts, written before any outside account was linked in the trial. See the trial list below.
- **Chapter 04:** how to deposit paper cash into a Cash Management Account, and the exact wording of the two core position choices on the application.
- **Chapter 05:** "most card and loan companies will move your due date if you ask" is general experience, not sourced.

## Before going public

- Add a `LICENSE` file (CC BY 4.0 proposed) and a license line in the README.
- Confirm the repository address in chapter 01 matches the public repository.

## To settle in the Full View trial

Seen on screen 2026-12-01, before linking: Full View is under Planning, with Net worth and Spending tabs. Fidelity accounts, including joint ones, appear automatically. The link box offers card issuers as well as banks. A terms-of-service prompt from eMoney comes first. A "Download transactions" button exists.

Seen after linking two large banks, 2026-12-01:

- Both linked, labeled "via Direct Web API". Balances were minutes old. Transactions went back to 1 January on the first day.
- Card balances came in for both banks. Card transactions came in for one bank only. The other bank's accounts were absent from the Spending tab's account list.
- Three of nine outside accounts arrived with the wrong type (a credit card and two zero-balance accounts labeled as investments). Several had unhelpful names.
- Spending categories were right for everyday card purchases and wrong for payments: a payment to the person's own card was counted as spending and made up most of the "spent" total.
- One brokerage asked for a token and a query ID instead of a sign-in, and could not be linked the ordinary way.

Still open:

- Whether a Fidelity account is strictly required.
- Whether the sign-in for the two banks happened on the bank's own page. The "Direct Web API" label suggests so. Chapter 04 says large banks "usually" connect this way.
- Whether the missing bank's transactions appear in Spending after a day or two.
- What "Download transactions" produces.
- Whether fixing an account's type moves the totals as expected, and how hiding an account works.
- How much works in the phone app.
- A test with a small bank or credit union, which may link differently.

## To settle in the dry run

- Whether Git must be installed separately on Windows for the Claude desktop app's Code tab.
- How the Chrome extension connects to the desktop app. The documentation describes this only for the command-line version.
- Minimum Windows and macOS versions for the desktop app.
- Whether a `CLAUDE.md` at the folder root is read automatically in the desktop app.

## Noted, no action needed

- **Wiki license.** Page footers say Creative Commons Attribution-ShareAlike 4.0. An older copyrights page says GNU Free Documentation License. This guide copies no wiki text, so neither binds it.
- **IRS Direct File.** Its pages now return "not found" and current IRS filing pages do not list it. The Taxes checklist should not mention it.
