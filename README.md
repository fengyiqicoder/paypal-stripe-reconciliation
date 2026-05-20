# PayPal & Stripe Reconciliation — Agent Skill

> Match PSP payouts to bank deposits to accounting. Catches the gross-vs-net trap that costs SMBs 2.9% of revenue visibility.

A Claude / Cursor / Codex / Copilot skill for reconciling **Stripe, PayPal, Square, Adyen, Braintree** payouts against your bank statements and accounting records.

## The problem this solves

PSPs net out fees, refunds, and chargebacks **before** depositing to your bank. The bank sees a single net number; your books need the gross. Most SMBs record net deposits as revenue — losing visibility into:

- True gross sales
- Effective fee rate (often 4%+ instead of the advertised 2.9%)
- Refund / chargeback patterns
- Currency conversion losses

## Install

```bash
npx skills add fengyiqicoder/paypal-stripe-reconciliation
```

## Quick start

Say things like:
> "Stripe payout doesn't match the bank"
>
> "Reconcile my Stripe for last month"
>
> "Where did the missing $X go?"

Claude activates the skill and runs the reconciliation workflow.

## What's inside

| File | What it covers |
|------|---------------|
| [SKILL.md](SKILL.md) | The 4-step reconciliation workflow + PSP-specific gotchas |
| [references/journal-patterns.md](references/journal-patterns.md) | Correct journal entries (clearing accounts, fees, refunds, chargebacks) |
| [references/psp-quirks.md](references/psp-quirks.md) | Stripe / PayPal / Square / Adyen quirks reference |

## Supported PSPs

- **Stripe** (including Connect platforms, Stripe Tax)
- **PayPal** (including Working Capital, eCheck delays)
- **Square** (including Instant Deposit, Square Capital)
- **Adyen** / **Braintree** (Interchange++)

## Who this is for

- **SMB owners** taking online payments who close their own books
- **Bookkeepers** managing multiple PSP-using clients
- **Finance analysts** doing due diligence on PSP-heavy businesses

## Companion skills

- [quickbooks-month-end-close](https://github.com/fengyiqicoder/quickbooks-month-end-close) — full month-end close after reconciliation
- [gmail-receipt-tracker](https://github.com/fengyiqicoder/gmail-receipt-tracker) — find missing PSP receipts

## License

MIT.
