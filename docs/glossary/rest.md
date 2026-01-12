# REST

Source: https://docs.primarybid.fr/docs/terms/rest/

---

## Definition

**REST** is the acronym for **REpresentational State Transfer**. It's an architectural style that guides the design, behaviour, and development of the World Wide Web.

## Key Principles

| Principle | Description |
|-----------|-------------|
| **Stateless** | Each request contains all information needed; no session state stored |
| **Client-Server** | Separation between client and server enables independent evolution |
| **Uniform Interface** | Consistent resource identification and manipulation via URIs |
| **Layered System** | Components can be added or modified independently |
| **Cacheable** | Responses indicate if they can be cached |

## Benefits for APIs

REST is used to create stateless, reliable web APIs, informally described as RESTful. Benefits include:

- **Simple Integration** - Much simpler to integrate than SOAP APIs
- **Ubiquitous Standards** - Uses HTTP protocol and JSON
- **Scalability** - Stateless design allows easy horizontal scaling
- **Flexibility** - Client and server can evolve independently

## PrimaryBid Implementation

The PrimaryBid Connect API follows REST architecture:

- Resources identified by URLs (`/offer`, `/subscription`)
- Standard HTTP methods (GET, POST, PUT)
- JSON data format
- Stateless authentication per request

## See Also

- [RESTful Web API](restful_web_api.md) - Implementation details
- [API](api.md) - General API concepts
- [Glossary Index](INDEX.md) - All terms
