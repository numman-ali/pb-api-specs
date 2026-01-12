# Follow-on

Source: https://docs.primarybid.fr/docs/terms/follow_on/

---

## Definition

The offering of new or existing shares once a company has completed its IPO and is publicly traded on an exchange.

## Types of Follow-on Offerings

| Type | Description |
|------|-------------|
| **Primary Placing** | Company issues new shares, raising additional capital |
| **Secondary Placing** | Existing shareholders sell their shares |
| **Mixed** | Combination of new and existing shares |

## Why Companies Do Follow-ons

- **Raise Capital** - Fund growth, acquisitions, or debt repayment
- **Provide Liquidity** - Allow early investors to exit
- **Strengthen Balance Sheet** - Improve financial position
- **Fund Specific Projects** - Finance expansion or R&D

## PrimaryBid Context

Follow-on offerings on PrimaryBid give retail investors access to participate alongside institutional investors when public companies raise additional capital.

## API Representation

Follow-on offers appear with `offerType: "follow_on"`:

```json
{
  "offerType": "follow_on",
  "details": {
    "type": "follow_on",
    "subType": "primary"
  },
  "issuer": {
    "companyName": "Company ABC",
    "ticker": "ABC",
    "exchangeMic": "XLON"
  }
}
```

## Difference from IPO

| Aspect | Follow-on | IPO |
|--------|-----------|-----|
| **Company Status** | Already public | Private going public |
| **Price Reference** | Existing market price | New price discovery |
| **Investor Familiarity** | Known company with track record | New to public markets |

## See Also

- [IPO](initial_public_offering.md) - Initial public offerings
- [Offer](offer.md) - All investment opportunities
- [Glossary Index](INDEX.md) - All terms
