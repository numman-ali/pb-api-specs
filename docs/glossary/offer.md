# Offer

Source: https://docs.primarybid.fr/docs/terms/offer/

---

## Definition

A public offering that involves the sale of equity shares or other financial instruments such as bonds to the public in order to raise capital.

## PrimaryBid Context

PrimaryBid provides access to the following offer types:

| Offer Type | Description |
|------------|-------------|
| **IPO** | Initial Public Offering - company's first public listing |
| **Follow-on** | Additional shares issued by an already-public company |
| **Bond** | Debt securities offering |
| **Block** | Large quantity share transactions |
| **SPAC** | Special Purpose Acquisition Company offerings |
| **Investment Trust** | Closed-end fund offerings (sub-category) |

The PrimaryBid Connect API provides all the offer metadata needed to provide a customisable branded experience for retail investors on your platform.

## API Representation

In the API, an offer object contains:

| Section | Description |
|---------|-------------|
| `id` | Unique offer identifier |
| `offerType` | Type of offer (ipo, follow_on, bond, etc.) |
| `details` | Status, country, membership requirements |
| `textProperties` | Disclaimers, instructions, announcements |
| `issuer` | Company information |
| `dates` | Start, end, and admission dates |
| `pricingAndOrderLimits` | Price, currency, min/max limits |

## Related Endpoints

- [GET /offer](../api/endpoints/getAllOffers.md) - Retrieve all offers
- [GET /offer/{offerId}](../api/endpoints/getOfferById.md) - Retrieve specific offer

## See Also

- [Subscription](subscription.md) - Investor participation in offers
- [Allocation](allocation.md) - Share distribution after offer closes
- [Glossary Index](INDEX.md) - All terms
