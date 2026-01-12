# RESTful Web API

Source: https://docs.primarybid.fr/docs/terms/restful_web_api/

---

## Definition

A **RESTful Web API** is an interface that's loosely based on HTTP methods and used by two computer systems to exchange information securely over the internet. Data is transmitted in JSON or XML format.

## Characteristics

| Feature | Description |
|---------|-------------|
| **HTTP-Based** | Uses standard HTTP methods (GET, POST, PUT, DELETE) |
| **Resource-Oriented** | Operations performed on resources identified by URLs |
| **Stateless** | No session state maintained between requests |
| **JSON/XML** | Data exchanged in structured formats |

## HTTP Methods in RESTful APIs

| Method | CRUD Operation | PrimaryBid Example |
|--------|----------------|-------------------|
| `GET` | Read | Retrieve offers, subscriptions |
| `POST` | Create | Create new subscription |
| `PUT` | Update | Cancel subscription |
| `DELETE` | Delete | (Not used in PrimaryBid API) |

## RESTful URL Structure

```
Base URL: https://api.primarybid.com

Resources:
  /offer              → Collection of offers
  /offer/{id}         → Specific offer
  /subscription       → Collection of subscriptions
  /subscription/{id}  → Specific subscription
```

## PrimaryBid Connect API

The PrimaryBid Connect API is a RESTful Web API that enables:

- Secure data exchange over HTTPS
- Standard HTTP authentication headers
- JSON request and response bodies
- Predictable URL patterns

## See Also

- [REST](rest.md) - Architectural principles
- [API](api.md) - General concepts
- [Request and Response Formats](../overview/request-and-response-format.md) - Data format details
- [Glossary Index](INDEX.md) - All terms
