# Correct Journal Entry Patterns for PSPs

## The wrong way (what most SMBs do)

```
DR  Bank                   $97.10
CR  Revenue                $97.10
```

This nets the fee into Revenue, hiding:
- The true gross sales number
- Effective fee rate
- Fee category in P&L (Stripe fees should be COGS or Operating, not netted against Revenue)

## The right way

### Pattern 1: Single customer payment

```
DR  PSP Clearing Account   $100.00   ← customer pays $100
CR  Revenue                $100.00

DR  Payment Processing Fee   $2.90   ← Stripe takes its cut
CR  PSP Clearing Account     $2.90

DR  Bank                    $97.10   ← Stripe pays out the net
CR  PSP Clearing Account    $97.10
```

End state: PSP Clearing = $0, Bank = +$97.10, Revenue = $100, Fees = $2.90

### Pattern 2: Refund

```
DR  Revenue (or Refund contra-revenue)   $100.00
CR  PSP Clearing Account                 $100.00
```

If the PSP refunds the fee, also:
```
DR  PSP Clearing Account     $2.90
CR  Payment Processing Fee   $2.90
```

Stripe **does refund the fee on full refunds within 90 days**. PayPal **does not**.

### Pattern 3: Chargeback (dispute lost)

```
DR  Bad Debt Expense (or Disputes Expense)   $100.00
DR  Chargeback Fee Expense                    $15.00
CR  PSP Clearing Account                     $115.00
```

### Pattern 4: End-of-month adjustment

If PSP Clearing has a non-zero balance at month end, that represents **funds in PSP not yet paid out** (or about to be). This should match the PSP's "Available Balance" on that date.

If it doesn't match, you have a missed transaction somewhere.

## Automating with QBO bank rules

In QBO, set up bank rules so deposits from "Stripe" or "PayPal" are auto-categorized to **PSP Clearing Account**, not Revenue.

Then weekly, manually:
1. Pull the PSP's weekly fee report
2. Post one journal entry: DR Fees, CR Clearing for the period's total

This gives you accurate gross/net/fees with low manual effort.

## When to use a separate account per PSP

**Always.** Co-mingling PSPs in one clearing account makes reconciliation impossible because payouts arrive at different times in different amounts.

Create:
- `Stripe Clearing` (Other Current Asset)
- `PayPal Clearing` (Other Current Asset)
- `Square Clearing` (Other Current Asset)
- Etc.
