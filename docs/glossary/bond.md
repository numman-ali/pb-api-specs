# Bond

Source: https://docs.primarybid.fr/docs/terms/bond/

---

## Definition

A loan from investors (lenders) to an issuing company (borrower).

## How Bonds Work

When you buy a bond, you are lending money to the issuer. In return, the issuer promises to:

1. Pay periodic interest (coupon payments)
2. Return the principal (face value) at maturity

## Bond Characteristics

| Term | Description |
|------|-------------|
| **Principal** | The amount borrowed (face value) |
| **Coupon** | Interest rate paid to bondholders |
| **Maturity** | Date when principal is repaid |
| **Yield** | Effective return on the bond investment |

## PrimaryBid Context

PrimaryBid provides access to bond offerings, allowing retail investors to participate in corporate and other bond issuances that were traditionally only available to institutional investors.

## Bond Offers in the API

Bond offers appear with `offerType: "bond"`:

```json
{
  "offerType": "bond",
  "details": {
    "type": "bond"
  },
  "pricingAndOrderLimits": {
    "acceptedCurrency": "GBP",
    "hardMinLimit": 1000,
    "hardMaxLimit": 100000
  }
}
```

## Differences from Equity Offers

| Aspect | Bond | Equity (Shares) |
|--------|------|-----------------|
| **Ownership** | Creditor relationship | Ownership stake |
| **Returns** | Fixed interest payments | Dividends + capital appreciation |
| **Priority** | Senior claim in bankruptcy | Junior claim |
| **Maturity** | Fixed term | Perpetual |

## See Also

- [Offer](offer.md) - Investment opportunities including bonds
- [IPO](initial_public_offering.md) - Equity offerings
- [Glossary Index](INDEX.md) - All terms
