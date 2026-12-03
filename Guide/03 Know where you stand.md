---
chapter: 3
last_checked: 2026-12-03
---
# 03 Know where you stand

## Why it matters

The money app shows balances. It does not show what each account is for, what each debt costs you, or whether your cards pay themselves. This chapter turns the list on your screen into your tracker: one short note per account, holding the facts that the rest of the guide works from.

## By hand

### A. See your tracker

1. **Install Obsidian.** It is the free app that displays this guide and your tracker. Download it from obsidian.md.
2. **Open the guide in it.** Start Obsidian, choose **Open folder as vault**, and select your `Money` folder. Open the note called [[Money Hub]]. It is empty for now.

### B. Make a note for each account

3. **Start from the list in your money app.** For every account it shows, make a note from the Account template and fill in `institution`, `kind`, `last4` and one line for `purpose`. Tick `linked`.
4. **Add what the app does not know about.** Prompts:
   - Old checking and savings accounts.
   - Store cards and "buy now, pay later" plans.
   - Retirement plans left at past jobs.
   - Investment apps, health savings accounts, payment apps that hold a balance.
   - Money owed to or by family.
5. **For each card and loan, find what it costs.** This is the part worth the effort. From the latest statement or the lender's site, fill in:
   - `apr`, the interest rate.
   - `balance` and `as_of`, today's date.
   - `minimum_payment` and `due_day`.
   - `autopay`: `full`, `minimum` or `off`.
6. **For each bank account,** fill in `monthly_fee` and how to avoid it (`fee_waiver`).
7. **Leave anything you can't find blank** and add its name to `unconfirmed`. Leave `two_step` blank for now. [[12 Lock it down]] fills it in.

### C. Check the number

8. **Compare your net worth.** Take the figure from the money app and adjust for anything that is not linked. If it differs from the line you wrote in chapter 02, correct the line in your [[Net Worth Log]].
9. **Look at [[Money Hub]].** The lists now show your real accounts, with your debts ranked by interest rate.

### Later, when you have ten minutes

Your credit reports list every card and loan in your name, including ones you forgot. They are free at AnnualCreditReport.com, the only official site. The [[Credit]] checklist covers them.

### Without a money app

Sign in to each bank, card and loan site in turn and fill in the same fields. Add up what you own and what you owe, and subtract.

## With Claude

Say this to Claude:

> Let's do chapter 03. Turn my account list into notes and find what each debt costs.

Claude will:
- Read the account list from your money app and write a note for each one.
- Ask the questions in step 4 and add what is missing.
- For each card and loan, wait for you to sign in, then read the interest rate, payment and autopay setting from the page. If you are not using the browser extension, it asks you for each figure instead.
- Show you each note's contents before saving, with nothing but the last four digits of any number.
- List what is still unknown, so you can find it later.

You do:
- Install Obsidian and open the `Money` folder in it.
- Sign in to each site yourself, including any code sent to your phone.
- Tell Claude about anything that has no website, such as money owed to family.

## In your tracker

- One note in `My Money/Accounts` for every account, card and loan.
- The **Debts by interest rate** list on [[Money Hub]] shows what to clear first.
- The **Needs data** list shows what is still blank.

## Common mistakes

- **Stopping at the accounts you use.** The forgotten ones are where fees and old debts hide.
- **Guessing an interest rate.** Leave it blank until you have seen it on a statement.
- **Writing a full account number in a note.** Last four only.
- **Feeling bad about the number.** It is a starting line, not a grade.

## Done when

- [ ] The `Money` folder is open in Obsidian.
- [ ] Every account, card and loan you know of has a note.
- [ ] Every card and loan note has an interest rate, or the rate is listed as unconfirmed.
- [ ] Your Net Worth Log line matches what you now know.

## Sources

- FTC, [Free credit reports](https://consumer.ftc.gov/articles/free-credit-reports).
- Bogleheads wiki, [personal finance planning start-up kit](https://www.bogleheads.org/wiki/Bogleheads%C2%AE_personal_finance_planning_start-up_kit).
