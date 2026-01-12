# Initial Public Offering (IPO)

Source: https://docs.primarybid.fr/docs/terms/initial_public_offering/

---

## Definition

The process through which a private company first offers its shares to the public. The newly-issued shares are listed on a stock exchange such as the London Stock Exchange (LSE) in the UK or the New York Stock Exchange (NYSE) or Nasdaq in the US.

## Alternative Names

The process is often called:
- **Going public**
- **Floating**
- **Listing**

## IPO Process

```
1. Company prepares for listing
2. Prospectus published
3. Marketing period (roadshow)
4. Price determined
5. Shares allocated
6. Trading begins
```

## PrimaryBid Context

PrimaryBid enables retail investors to participate in IPOs, providing access to offerings that were traditionally limited to institutional investors. Retail investors can subscribe through partner platforms using the PrimaryBid Connect API.

## API Representation

IPO offers appear with `offerType: "ipo"`:

```json
{
  "offerType": "ipo",
  "offerSubType": "standard_ipo",
  "details": {
    "type": "ipo",
    "status": "open_for_subscription"
  },
  "dates": {
    "offerStartDateTime": "2024-01-15T08:00:00Z",
    "offerEndDateTime": "2024-01-20T17:00:00Z",
    "admissionDateTime": "2024-01-22T08:00:00Z"
  }
}
```

## IPO Sub-types

| Sub-type | Description |
|----------|-------------|
| `standard_ipo` | Traditional IPO process |
| `spac_ipo` | SPAC initial listing |
| `direct_listing` | Listing without new capital raise |

## Key Documents

- **Prospectus** - Legal document with company and offer details
- **Pricing Statement** - Final offer price announcement

## See Also

- [Follow-on](follow_on.md) - Subsequent offerings
- [SPAC](spac.md) - Alternative listing method
- [Offer](offer.md) - All investment opportunities
- [Glossary Index](INDEX.md) - All terms
