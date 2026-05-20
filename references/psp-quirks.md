# PSP-Specific Quirks Reference

## Stripe

| Quirk | Impact | How to find |
|-------|--------|-------------|
| Instant Payout fee 1% on top | Eats margin | Payout list → "Speed: Instant" rows |
| Stripe Tax | Adds line to checkout, goes to Sales Tax Liability | Tax Settings → Reports |
| Application fees (Connect) | Nested fee inside Stripe fee | Connect dashboard |
| Dispute fee $15 even if you win | Always charged | Disputes page |
| 3D Secure double-charge appearance | Shows as auth + capture in different reports | Filter by `authorization` vs `charge` |
| Adaptive pricing (intl cards) | Adds 1-2% on top | Pricing → International cards |
| Stripe Climate auto-deduct | Charity contribution | Settings → Climate |

## PayPal

| Quirk | Impact | How to find |
|-------|--------|-------------|
| PayPal Working Capital | Hold-back % of every sale | Reports → Activity → Filter "Working Capital" |
| eCheck delay 3-5 days | Pending in PSP, not yet in bank | Status: "Pending" |
| Currency conversion spread | 2.5-4% above market | Multi-currency Activity report |
| Goods & Services vs Friends & Family | F&F has no fee but no protection | Transaction type column |
| Micropayments pricing | 5% + $0.05 (for txns <$10) | Settings → fees |
| Mass Payout fees | $0.25 per recipient | Mass Payment report |
| Refund fee non-refundable since 2019 | Lost on every refund | Refund Activity report |

## Square

| Quirk | Impact | How to find |
|-------|--------|-------------|
| Instant Deposit 1.75% | Eats margin | Deposits → speed |
| Square Capital % hold-back | Variable deposit amount | Capital section |
| Card-on-File 3.5% + $0.15 | Higher than tap rate | Per-transaction breakdown |
| Manual Entry 3.5% + $0.15 | Higher than tap rate | Same |
| Gift card liability | Stays on books till redeemed | Gift Card Liability report |
| Tips passthrough | Not revenue — passes to employee | Tip report |

## Adyen / Braintree (enterprise)

| Quirk | Impact | How to find |
|-------|--------|-------------|
| Interchange++ pricing | Variable per transaction | Per-txn breakdown CSV |
| Settlement currency ≠ presentment | FX gain/loss on every txn | Settlement detail |
| Scheme fees passed through | Adds ~0.1-0.3% above quoted rate | Fee schedule |

## Common to all PSPs

| Quirk | Impact |
|-------|--------|
| Reserve / rolling hold | Cash unavailable for X days; treat as restricted asset |
| Account freeze | All payouts halt; do not delete account |
| Cross-border fees | Card issuer's country ≠ merchant's = +1% typically |
| Chargeback ratio thresholds | >1% triggers PSP review |
| 1099-K reporting threshold | US: $20K + 200 txns (changes yearly) |
