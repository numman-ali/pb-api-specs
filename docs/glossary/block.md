# Block

Source: https://docs.primarybid.fr/docs/terms/block/

---

## Definition

A transaction involving a large number of shares that are traded in a single transaction.

## PrimaryBid Context

Block trades represent significant share transactions, typically involving institutional-sized orders. In the context of PrimaryBid offerings, blocks may be used to describe large allocation units or significant investor orders.

## Characteristics

| Characteristic | Description |
|----------------|-------------|
| **Size** | Significantly larger than typical retail orders |
| **Execution** | Often executed outside regular market channels |
| **Pricing** | May receive different pricing than smaller orders |
| **Timing** | Can be negotiated separately |

## In Capital Markets

Block trades are common in:

- Secondary market transactions
- Institutional placements
- Large shareholder exits
- Accelerated bookbuilds

## API Relevance

Block offers may appear as an `offerType` in the PrimaryBid API:

```json
{
  "offerType": "block",
  "details": {
    "type": "block"
  }
}
```

## See Also

- [Offer](offer.md) - Investment opportunities including blocks
- [Subscription](subscription.md) - Placing orders
- [Glossary Index](INDEX.md) - All terms
