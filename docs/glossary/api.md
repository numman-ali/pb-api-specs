# API

Source: https://docs.primarybid.fr/docs/terms/api/

---

## Definition

**API** stands for **Application Programming Interface**. It is a set of rules that enables two or more computer programs to exchange information.

## PrimaryBid Context

The PrimaryBid Connect API allows partner platforms to:

- Retrieve available investment offers
- Submit investor subscriptions
- Track subscription status
- Receive allocation results
- Get real-time event notifications via webhooks

## API Characteristics

| Characteristic | PrimaryBid Connect API |
|----------------|------------------------|
| **Architecture** | RESTful |
| **Data Format** | JSON |
| **Protocol** | HTTPS |
| **Authentication** | API Key + Secret |
| **Rate Limit** | 150 requests per second |

## HTTP Methods Used

| Method | Purpose |
|--------|---------|
| `GET` | Retrieve resources (offers, subscriptions, allocations) |
| `POST` | Create new resources (subscriptions) |
| `PUT` | Update existing resources (cancel subscriptions) |

## Base URLs

| Environment | URL |
|-------------|-----|
| **Staging** | `https://stagingapi.primarybid.com` |
| **Production** | `https://api.primarybid.com` |

## See Also

- [REST](rest.md) - Architectural style
- [RESTful Web API](restful_web_api.md) - Implementation details
- [Introduction](../overview/introduction.md) - API overview
- [Glossary Index](INDEX.md) - All terms
