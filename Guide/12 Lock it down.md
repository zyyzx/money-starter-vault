---
chapter: 12
last_checked: 2026-12-03
---
# 12 Lock it down

## Why it matters

You now have your money organized, and several new accounts made along the way. This chapter goes back over all of it and locks the doors.

Most people who lose money to fraud lose it through a reused password, a stolen text-message code, or a loan opened in their name. Three habits close those doors: a password manager, two-step sign-in, and a credit freeze. It comes last in this guide so that you see results first. Don't leave it for long, and don't skip it.

## By hand

### A. Password manager

A password manager remembers a different, long password for every site. You remember one password, the one that opens the manager.

1. **Install one.** This guide uses Bitwarden, whose free plan covers unlimited passwords on all your devices. 1Password (paid) and Apple Passwords (free on Apple devices) are fine alternatives. Install it on your computer's browser and on your phone.
2. **Create a master password.** Make it four or five unrelated words, such as a phrase only you would think of. Write it on paper and keep the paper somewhere safe at home. If you forget it, nobody can recover it for you.
3. **Add your email account first,** then your banks and cards. Each time you add one, let the manager create a new password for that site and save it.
4. **Add the accounts you made during this guide:** Claude, your money app, your hub, your IRA, and Rakuten if you used it. If you reused a password on any of them, change it now.
5. **From now on,** let the manager fill in passwords. If it does not offer to fill one in, check the web address. You may be on a fake site.

### B. Two-step sign-in

Two-step sign-in asks for a second proof after your password, so a stolen password is not enough.

1. **Install an authenticator app** on your phone, such as Google Authenticator or Microsoft Authenticator. It shows a six-digit code that changes every half minute.
2. **Turn on two-step sign-in for your email first.** Whoever controls your email can reset every other password. Look in the email account's security settings.
3. **Then your password manager and your money app,** which sees every other account. **Then each bank, card and investment site.** Where a site offers a choice, prefer a passkey or an authenticator app. A text message is weaker but far better than nothing.
4. **Save the backup codes.** Most sites give you one-time backup codes in case you lose your phone. Store them in the password manager entry for that site.

### C. Credit freeze

A credit freeze stops lenders from seeing your credit file, so nobody can open a loan or card in your name. It is free. It does not affect your existing cards or your credit score. When you want to apply for credit yourself, you lift it for a few days.

1. **Freeze your file at all three credit bureaus.** Each has its own page, and each will ask you to create an account and prove who you are.
   - Equifax: equifax.com/personal/credit-report-services/credit-freeze
   - Experian: experian.com/freeze/center.html
   - TransUnion: transunion.com/credit-freeze
2. **Save each bureau's login in your password manager.**
3. **Ignore offers of a paid "credit lock" or monitoring plan.** The free freeze is what you want.

### D. A habit for life

Nobody from a real bank, the government or a tech company will ever ask for your password or a sign-in code, or ask you to move money to "keep it safe". If someone does, hang up and call the number printed on your card.

## With Claude

Say this to Claude:

> Let's do chapter 12. Walk me through locking down my accounts.

Claude will:
- Take you through A, B and C in order, one step at a time, and open the right page for each.
- Go down your account notes and tick `two_step` on each one as you turn it on.
- Update your progress.

You do:
- Everything that involves a password, a code or your identity. That is nearly all of this chapter. Tell Claude "done" after each step. Claude does not need to see any of it.

## In your tracker

- `two_step` ticked on every account note where you turned it on.
- In `My Money/Progress.md`, a line saying where the paper copy of your master password is kept. Describe the place, not the password.

## Common mistakes

- **Putting this chapter off indefinitely.** Everything before it is easier to lose without it.
- **Reusing one password "just for unimportant sites".** Those are the ones that leak.
- **Skipping email.** It is the key to everything else.
- **Storing the master password only in your head.** Write it down on paper.
- **Freezing at one bureau.** Lenders use all three.
- **Paying for a lock or monitoring.** The freeze is free and stronger.

## Done when

- [ ] A password manager is on your computer and your phone.
- [ ] Your master password is written on paper in a safe place.
- [ ] Every account you made during this guide is in the manager with its own password.
- [ ] Two-step sign-in is on for your email, your password manager and your money app.
- [ ] Two-step sign-in is on for each bank, card and investment account.
- [ ] Your credit is frozen at Equifax, Experian and TransUnion.

## Sources

- FTC, [Credit freeze or fraud alert: what's right for your credit report?](https://consumer.ftc.gov/articles/credit-freeze-or-fraud-alert-whats-right-your-credit-report)
- [Equifax](https://www.equifax.com/personal/credit-report-services/credit-freeze/), [Experian](https://www.experian.com/freeze/center.html) and [TransUnion](https://www.transunion.com/credit-freeze) freeze pages.
- Bitwarden, [plans and pricing](https://bitwarden.com/pricing/).
- Bogleheads wiki, [Credit freeze](https://www.bogleheads.org/wiki/Credit_freeze).
