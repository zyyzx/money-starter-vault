---
chapter: 7
last_checked: 2026-12-01
---
# 07 High-interest debt

## Why it matters

Paying off a debt that charges 24% a year is the same as earning 24% a year, with no risk. No investment offers that. So after a starter emergency fund and any employer match, clearing expensive debt comes before investing.

## By hand

1. **List every debt.** Credit cards with a balance, car loans, student loans, personal loans, medical bills on a payment plan, money owed to family. Each one gets an account note.
2. **Find the interest rate for each.** It is on the statement, usually labeled APR (annual percentage rate). Also note the balance and the minimum payment.
3. **Sort them into three groups.** These ranges are a rule of thumb, not a law.

   | Group | Interest rate | What to do |
   |---|---|---|
   | High | About 10% and up. Most credit cards. | Pay off as fast as you can, before investing beyond the employer match. |
   | Medium | About 6% to 9% | Pay on schedule. Extra payments are worth it once your retirement accounts are being funded. |
   | Low | About 5% and under | Pay on schedule. No rush. |

4. **Put every debt on automatic minimum payments.** A missed payment costs a fee and hurts your credit. This is the floor, not the plan.
5. **Send every spare dollar to one debt at a time.** Two ways to choose:
   - **Highest rate first.** Costs the least interest in total. This is the default.
   - **Smallest balance first.** Costs a little more, but you finish one sooner. Use it if a quick win will keep you going.
   
   When one is cleared, move its whole payment to the next.
6. **Stop adding to the pile.** While a card carries a balance, do not use it for new spending. Use a debit card or a card you pay in full.
7. **Try to lower the rate.** Call the card company and ask. It costs one phone call. A 0% balance-transfer card can help only if you will clear the balance before the offer ends and you stop using the old card. It usually charges a fee up front.
8. **Federal student loans are a special case.** They come with payment plans tied to income and other protections that private loans lack. Check your options at studentaid.gov before paying extra, and before you refinance with a private lender, because refinancing gives those protections up.

## With Claude

Say this to Claude:

> Let's do chapter 07. Rank my debts and help me pick a payoff order.

Claude will:
- Read your account notes and show your debts sorted by interest rate, with the three groups marked.
- Ask you for any rate, balance or minimum payment that is missing. Read them from your statements.
- Show how the two payoff orders compare for your debts.
- Create a goal note for the first debt you will clear, and update your progress.

You do:
- Choose the payoff order.
- Set up the automatic payments and make the extra payments yourself.

## In your tracker

- Each debt's account note has `apr`, `balance`, `as_of`, `minimum_payment`, `due_day` and `autopay`.
- A note `Goal - Clear <name of the debt>` for the one you are attacking first. For a debt goal, `saved` means the amount paid off so far.
- The **Debts by interest rate** view on [[Money Hub]] shows the order.

## Common mistakes

- **Spreading extra money thinly across every debt.** One at a time finishes faster.
- **Investing while a card balance grows.** Take the employer match, then clear the card.
- **Closing a card the moment it is paid off.** Keeping it open with no balance usually does no harm. Stop using it if it tempts you.
- **Draining the whole emergency fund to pay a card.** Keep the one-month starter fund, or the next surprise goes straight back on the card.

## Done when

- [ ] Every debt has a note with its rate, balance and minimum payment.
- [ ] Every debt has an automatic payment for at least the minimum.
- [ ] You have picked which debt gets the extra money.
- [ ] A goal note exists for it.

## Sources

- Bogleheads wiki, [Prioritizing investments](https://www.bogleheads.org/wiki/Prioritizing_investments) and [Paying down loans versus investing](https://www.bogleheads.org/wiki/Paying_down_loans_versus_investing).
- Federal Student Aid, [studentaid.gov](https://studentaid.gov).
