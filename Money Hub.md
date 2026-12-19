# Money Hub

Your front page. Everything below fills in as you work through the [[Start Here|guide]]. To see what a filled-in version looks like, open [[Example Hub]].

## What lives where

| Thing | Where it lives |
|---|---|
| Balances, transactions, net worth right now | Simplifi or Fidelity Full View (or each bank's own site) |
| Facts about each account: what it is for, its interest rate, whether autopay is on | A note in `My Money/Accounts` |
| Bills and subscriptions | A note in `My Money/Bills` |
| What you are saving toward | A note in `My Money/Goals` |
| Insurance | A note in `My Money/Policies` |
| Your net worth over time | [[Net Worth Log]], one line a month |
| Passwords, full account numbers, card photos | Your password manager. Never in a note. |
| Dates you must not miss | Your calendar or reminders app |

## Needs attention

Debts, highest interest rate first:

![[Money.base#Debts by interest rate]]

Cards and loans that are not paid in full automatically:

![[Money.base#Autopay gaps]]

Subscriptions you marked to think about:

![[Money.base#Subscriptions to review]]

Notes with something still to find out:

![[Money.base#Needs data]]

## Everything

![[Money.base#Accounts]]

![[Money.base#Bills by due day]]

![[Money.base#Goals]]

![[Money.base#Policies by renewal]]

Bonuses you are working on, from a bank or a card:

![[Money.base#Bonuses in progress]]

Accounts you have not linked in Simplifi or Full View yet:

![[Money.base#Not yet linked]]

## Net worth

![[Net Worth Log]]

## Rules for your notes

- One note per account, bill, goal or policy. Make a new one from the matching template in `Templates`.
- Name it so you can tell it apart: `Account - Fidelity Roth IRA 8846`, `Bill - Internet`, `Goal - Emergency fund`, `Policy - Renters`.
- Last four digits only. No passwords, no full account numbers, no Social Security number.
- If you don't know something, leave it empty and add the field's name to `unconfirmed`. The note then appears under "Needs attention" until you find out.
- Money is a plain number with no dollar sign or commas: `1840`, not `$1,840`.
- Dates are written year-month-day: `2027-03-03`.

## Words used in the notes

| Field | Use one of |
|---|---|
| `kind` (account) | `checking`, `savings`, `credit-card`, `loan`, `retirement`, `brokerage`, `hsa`, `other` |
| `account_status` | `open`, `closed` |
| `autopay` (card or loan) | `full`, `minimum`, `off` |
| `cadence` (bill) | `weekly`, `monthly`, `quarterly`, `yearly` |
| `keep` (bill) | `keep`, `review`, `cancelled` |
| `goal_status` | `active`, `reached`, `paused` |
| `kind` (policy) | `health`, `renters`, `home`, `auto`, `life`, `disability`, `umbrella`, `other` |
| `policy_status` | `active`, `ended` |
| `two_step`, `beneficiary_set`, `linked`, `bonus_received` | ticked or not ticked |
