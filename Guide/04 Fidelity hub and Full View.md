---
chapter: 4
last_checked: 2026-12-01
---
# 04 Fidelity hub and Full View

## Why it matters

Money is easier to manage when it flows through one place. A **hub** is the single account your pay lands in and your bills are paid from. This chapter also sets up **Full View**, a free screen at Fidelity that shows your accounts from other banks and adds up your net worth for you.

This guide uses Fidelity so that your everyday account, your retirement account and your net worth are behind one sign-in. It is an example, not the only good choice. Schwab offers a similar combination. If your current bank charges no fees and you like it, you can keep it as your hub and use Fidelity only for Full View and for investing.

## What you are opening

A **Fidelity Cash Management Account** works like a checking account. When last checked it had:

- No monthly fee and no minimum balance.
- A debit card, with fees charged by other banks' cash machines refunded.
- Checks, bill pay, direct deposit and check deposit by phone.

Three things to know:

- **It is a brokerage account, not a bank account.** Your cash is held in what Fidelity calls the core position. You choose between a program that spreads your cash across FDIC-insured banks, and a government money market fund, which is not FDIC insured. The application explains both.
- **It is for cash.** An account opened since late September 2026 cannot hold stock or index funds. Investing happens in your IRA ([[09 IRA]]).
- **Find out how you would deposit paper cash** before relying on it, if you are ever paid in cash.

## By hand

### A. Open the hub

1. **Open the account.** On fidelity.com choose "Open an account", then the Cash Management Account. Expect to type your Social Security number, home address and employer.
2. **Choose the core position** when asked. Read both descriptions.
3. **Turn on security straight away.** In the security settings: two-step sign-in using an authenticator app or a passkey, text alerts, and the money transfer lock, which blocks transfers out until you switch it off.
4. **Name a beneficiary.**
5. **Add it to your password manager** and make an account note.

### B. Move your money flow

6. **Link your old bank account** and move a small amount across as a test.
7. **Move your direct deposit.** Your employer's payroll site asks for a routing number and an account number. Both are on the account's page at Fidelity. Copy them yourself, straight into the payroll site.
8. **Keep the old account open** until two paychecks have landed in the hub and every bill has moved ([[05 Bills on autopilot]]). Then close it, or keep it if it costs nothing.

### C. Set up Full View

9. **Open it.** On fidelity.com choose **Planning**, then the **Net worth** tab. Your Fidelity accounts are already there.
10. **Link an outside account.** Choose **Edit/Link Accounts**, then search for your bank or pick its logo.
    - The first time, you are asked to agree to terms of service. Full View is run by eMoney Advisor, a Fidelity affiliate, under its own terms and privacy policy. Read them and decide.
    - You then sign in to your bank so its balances can be fetched. Large banks usually connect through their own approval page. Others may ask you to give your bank login to eMoney. If you are not comfortable with that for a particular bank, skip it and update that balance by hand once a month.
11. **Link the accounts that matter most first:** your old checking, your savings, each credit card, then loans and outside retirement accounts. One sign-in brings in every account you hold at that bank.
12. **Skip anything that asks for a "token" or an "ID" you have never heard of.** Some investment companies cannot be linked with a normal sign-in. Track those by hand.
13. **Check what came in.** Open **Edit/Link Accounts**, then the **Edit accounts** tab. In testing, about one account in three needed fixing.
    - **Type.** A credit card can arrive labeled as an investment, which puts it in the wrong total. Use the pencil next to it to correct the type.
    - **Name.** Accounts can arrive as a row of stars and four digits, or with several cards all called "CREDIT CARD". Match each to your account notes by its balance and last four digits.
    - **Old accounts.** Closed accounts with a zero balance can appear. Hide them.
14. **Hide anything that is not yours.** A joint or family account at Fidelity is counted automatically. Hide it if it should not be part of your net worth.
15. **Add what cannot be linked.** A home or another large asset can be typed in by hand.
16. **Check the total against what you know.** Compare the net worth figure with the one you worked out in [[03 Know where you stand]]. If they differ by much, a type is wrong or an account is missing.
17. **Read your net worth** and add a line to your [[Net Worth Log]].

Full View only shows information. It cannot move money. The figures are estimates fetched from each bank. Balances were a few minutes old in testing, and the page says some changes take a day or two to show.

**Use Full View for balances, not for a spending total.** Its Spending tab is useful for scrolling through transactions. In testing, though, a payment from a bank account to the person's own credit card was counted as spending, which made the total several times too large, and one bank's cards did not appear there at all. Your spending review in [[05 Bills on autopilot]] handles this properly.

## With Claude

Say this to Claude:

> Let's do chapter 04. Help me open my hub account and set up Full View.

Claude will:
- Explain the two core position options in plain words. It will not choose for you.
- Bring you to each page: the application, the security settings, Full View.
- Turn on alerts after showing you each one and getting a yes.
- Read your net worth from Full View and write the Net Worth Log line.
- Read the list of linked accounts and point out any with the wrong type, an unclear name or a zero balance, and compare the total with your notes.
- Tick `in_full_view` on each account note as you link it, and show which accounts are left.

You do:
- Fill in and submit the application.
- Set up two-step sign-in and the transfer lock, since both involve codes.
- Move your direct deposit and make the test transfer.
- Read and accept the Full View terms, and sign in to each outside bank.

## In your tracker

- A note `Account - Fidelity Cash Management <last 4>` with `kind: checking` and `purpose` set to "The hub".
- `in_full_view` ticked on every account you linked. The **Not yet in Full View** list on [[Money Hub]] shows the rest.
- A new line in your Net Worth Log.

## Common mistakes

- **Closing the old account too early.** A bill or a paycheck still pointing at it will bounce.
- **Leaving the transfer lock off.** Turn it on, and switch it off only for the minutes you need it.
- **Counting someone else's account.** Hide joint or family accounts that are not your money.
- **Treating the Full View number as exact.** It is a good estimate. Your statements are the record.

## Done when

- [ ] The hub account is open, with two-step sign-in, alerts and the transfer lock on.
- [ ] A beneficiary is named.
- [ ] Your direct deposit is pointed at the hub, or you have a date to do it.
- [ ] Your main outside accounts are linked in Full View, or you have decided to track them by hand.
- [ ] Every linked account has the right type, and accounts that are not yours are hidden.
- [ ] Your Net Worth Log has a line read from Full View.

## Sources

- Fidelity, [Cash Management Account overview](https://www.fidelity.com/spend-save/fidelity-cash-management-account/overview) and [frequently asked questions](https://www.fidelity.com/spend-save/faqs-cash-management-account).
- Fidelity, [Full View questions and answers](https://www.fidelity.com/go/full-view-faqs).
- Fidelity, [How two-factor authentication works](https://www.fidelity.com/security/how-two-factor-authentication-works) and [security overview](https://www.fidelity.com/security/overview).
- Fidelity, [Customer Protection Guarantee](https://www.fidelity.com/security/customer-protection-guarantee).
- Full View screens as seen on 2026-12-01.
