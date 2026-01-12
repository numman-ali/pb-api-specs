# Glossary Index

Comprehensive terminology reference for PrimaryBid Connect API.

## Business Terms

Terms related to financial instruments and processes.

| Term | Document | Category |
|------|----------|----------|
| [Allocation](allocation.md) | Share allocation after offer closes | Financial |
| [Block](block.md) | Large quantity order or trade | Trading |
| [Bond](bond.md) | Debt security instrument | Financial |
| [Follow On](follow_on.md) | Secondary offering by public company | Financial |
| [Initial Public Offering (IPO)](initial_public_offering.md) | Company's first public stock offering | Financial |
| [Investment Trust](investment_trust.md) | Closed-end investment fund | Financial |
| [Offer](offer.md) | PrimaryBid investment opportunity | Core Concept |
| [SPAC](spac.md) | Special Purpose Acquisition Company | Financial |
| [Subscription](subscription.md) | Investor participation in an offer | Core Concept |

## Technical Terms

Terms related to API and technology.

| Term | Document | Category |
|------|----------|----------|
| [API](api.md) | Application Programming Interface | Technical |
| [REST](rest.md) | Representational State Transfer | Technical |
| [RESTful Web API](restful_web_api.md) | REST-based web service | Technical |
| [Webhook](webhook.md) | Real-time event notification | Technical |

## Special Entries

| Term | Document | Note |
|------|----------|------|
| [Term Name](term_name.md) | Template or placeholder entry | Meta |

---

## Glossary Categories Summary

| Category | Terms | Description |
|----------|-------|-------------|
| **Core Concepts** | 2 | Essential PrimaryBid terms (Offer, Subscription) |
| **Financial Instruments** | 6 | Securities and offerings (Bond, IPO, SPAC, etc.) |
| **Trading & Orders** | 2 | Trading-related terms (Allocation, Block) |
| **Technical/API** | 4 | Technology and integration terms |
| **Total** | 14 | Complete glossary |

---

## Alphabetical Index

1. [Allocation](allocation.md)
2. [API](api.md)
3. [Block](block.md)
4. [Bond](bond.md)
5. [Follow On](follow_on.md)
6. [Initial Public Offering](initial_public_offering.md)
7. [Investment Trust](investment_trust.md)
8. [Offer](offer.md)
9. [REST](rest.md)
10. [RESTful Web API](restful_web_api.md)
11. [SPAC](spac.md)
12. [Subscription](subscription.md)
13. [Term Name](term_name.md)
14. [Webhook](webhook.md)

---

## Core Concept Definitions

### Offer
A PrimaryBid offer represents an investment opportunity made available to retail investors. Offers include all relevant details such as company information, pricing, volume, and timing.

**Related Documentation:**
- [API: Get All Offers](../api/endpoints/getAllOffers.md)
- [API: Get Offer By ID](../api/endpoints/getOfferById.md)

### Subscription
A subscription represents an investor's participation in a PrimaryBid offer. Subscriptions are created when an investor places an order and can be managed through the API.

**Related Documentation:**
- [API: Get All Subscriptions](../api/endpoints/getAllSubscriptions.md)
- [API: Create Subscription](../api/endpoints/addSubscription.md)
- [API: Get Subscription By ID](../api/endpoints/getSubscriptionById.md)
- [API: Cancel Subscription](../api/endpoints/cancelSubscription.md)

### Allocation
The final distribution of shares to investors after an offer closes. Allocations may be full, partial, or zero depending on demand and allocation rules.

**Related Documentation:**
- See [Complete API Reference](../api/api-reference.md) for allocation endpoints

### Webhook
A mechanism for real-time event notifications. When specific events occur (e.g., offer status change, allocation finalized), PrimaryBid sends HTTP POST requests to your configured endpoint.

**Related Documentation:**
- [Webhooks Guide](../overview/webhooks.md)

---

## Term Relationships

```
Investment Opportunities:
  └─ Offer Types:
      ├─ Bond
      ├─ Initial Public Offering (IPO)
      ├─ Follow On
      ├─ SPAC
      └─ Investment Trust

Order Flow:
  1. Offer (available)
  2. Subscription (investor orders)
  3. Block (large orders)
  4. Allocation (final distribution)

Technical Integration:
  └─ API Communication:
      ├─ REST/RESTful Web API (architecture)
      ├─ API (interface)
      └─ Webhook (notifications)
```

---

## Usage Context

### For Developers

Key technical terms to understand:
- [API](api.md) - The interface you're integrating with
- [REST](rest.md) & [RESTful Web API](restful_web_api.md) - Architectural style
- [Webhook](webhook.md) - Real-time notifications

**Start Here:** [Technical Implementation Guide](../overview/INDEX.md)

### For Business Analysts

Key business terms to understand:
- [Offer](offer.md) - What you're distributing
- [Subscription](subscription.md) - Customer orders
- [Allocation](allocation.md) - Final distribution
- [IPO](initial_public_offering.md), [Bond](bond.md), [SPAC](spac.md) - Offer types

**Start Here:** [Introduction](../overview/introduction.md)

---

## Additional Glossary Resources

### Main Glossary Document

For a comprehensive glossary with all terms in one document, see:
- [Overview: Glossary](../overview/glossary.md) - Complete inline glossary (5.1 KB)

### FAQs

For terminology-related questions, see:
- [FAQs](../overview/faqs.md) - Frequently asked questions

---

## Quick Links

- [Complete API Reference](../api/INDEX.md)
- [Overview Documentation](../overview/INDEX.md)
- [Back to Documentation Root](../../README.md)

---

**Last Updated:** 2026-01-12
**Total Terms:** 14
**Categories:** Business (9) | Technical (4) | Meta (1)
