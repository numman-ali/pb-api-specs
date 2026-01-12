# API Reference Index

Complete PrimaryBid Commercial API (v2.0) documentation.

## Complete Documentation

| Resource | Description | Size |
|----------|-------------|------|
| [API Reference (Complete)](api-reference.md) | Full API specification with all endpoints | 29.3 KB |
| [API Page Screenshot](api-page-screenshot.png) | Visual reference of documentation page | Image |

---

## Endpoints by Category

### Offers

Retrieve information about PrimaryBid offers.

| Method | Endpoint | Description | Documentation |
|--------|----------|-------------|---------------|
| `GET` | `/offers` | Retrieve all accessible PrimaryBid offers | [getAllOffers.md](endpoints/getAllOffers.md) |
| `GET` | `/offers/{id}` | Get a specific offer by its identifier | [getOfferById.md](endpoints/getOfferById.md) |

**Use Cases:**
- Discover available investment opportunities
- Monitor offer status and details
- Track offer lifecycle from open to closed

---

### Subscriptions

Manage investor subscriptions to PrimaryBid offers.

| Method | Endpoint | Description | Documentation |
|--------|----------|-------------|---------------|
| `GET` | `/subscriptions` | Retrieve all subscriptions | [getAllSubscriptions.md](endpoints/getAllSubscriptions.md) |
| `POST` | `/subscriptions` | Create a new subscription for an open offer | [addSubscription.md](endpoints/addSubscription.md) |
| `GET` | `/subscriptions/{id}` | Get specific subscription details | [getSubscriptionById.md](endpoints/getSubscriptionById.md) |
| `PUT` | `/subscriptions/{id}/cancel` | Cancel a subscription | [cancelSubscription.md](endpoints/cancelSubscription.md) |

**Use Cases:**
- Submit investor orders for offers
- Retrieve subscription status
- Manage and cancel subscriptions
- Track subscription lifecycle

---

### Health & Monitoring

| Method | Endpoint | Description | Documentation |
|--------|----------|-------------|---------------|
| `GET` | `/healthcheck` | Get API health status | See [complete API reference](api-reference.md) |

---

## Authentication

All API endpoints require authentication using one or more of the following methods:

### Supported Authentication Methods

1. **primary-bid-api-secret**
   - API key-based authentication
   - Provided during onboarding

2. **primary-bid-api-subscription**
   - Subscription-based authentication
   - For subscription-specific operations

3. **basic**
   - HTTP Basic Authentication
   - Username and password credentials

**See:** [Authentication Documentation](../overview/authentication.md) for detailed implementation.

---

## API Specifications

### Base Information

- **API Version:** 2.0
- **API Name:** PrimaryBid Commercial API
- **Description:** PrimaryBid Commercial Integrations API
- **Documentation Standard:** OpenAPI 3.0
- **Content Type:** `application/json`

### Technical Details

- **Protocol:** HTTPS
- **Architecture:** REST
- **Response Format:** JSON
- **Request Format:** JSON

### Rate Limiting

See [Rate Limits Documentation](../overview/rate-limits.md) for throttling policies.

### Error Handling

See [Error Handling Documentation](../overview/http-error-codes.md) for HTTP status codes and error responses.

---

## Endpoint Categories Summary

| Category | Endpoints | Purpose |
|----------|-----------|---------|
| **Offers** | 2 | Retrieve offer information |
| **Subscriptions** | 4 | Manage investor subscriptions |
| **Healthcheck** | 1 | Monitor API status |
| **Total** | 7 | Complete API surface |

---

## Request Patterns

### Common Query Parameters

Most GET endpoints support:

- **modifiedAfter** - Filter results by modification date (ISO 8601 format)
- **pagination parameters** - See [Pagination Documentation](../overview/pagination.md)

### Idempotency

POST requests support idempotency keys. See [Idempotency Documentation](../overview/idempotency.md).

### Webhooks

Real-time notifications available for key events. See [Webhooks Documentation](../overview/webhooks.md).

---

## Integration Resources

### Documentation

- [Getting Started Guide](../overview/getting-started-1.md) - Step-by-step integration
- [Data Flow Overview](../overview/data-flow-overview.md) - Understanding data movement
- [Request & Response Formats](../overview/request-and-response-format.md) - Data structures

### Reference

- [Complete API Reference](api-reference.md) - Full specification (29KB)
- [Glossary](../overview/glossary.md) - API terminology
- [FAQs](../overview/faqs.md) - Common questions

---

## API Workflow

### Typical Integration Flow

1. **Authenticate**
   - Obtain API credentials
   - Configure IP whitelist
   - Test connectivity

2. **Discover Offers**
   - `GET /offers` - List all available offers
   - `GET /offers/{id}` - Get specific offer details

3. **Create Subscriptions**
   - `POST /subscriptions` - Submit investor orders

4. **Monitor Status**
   - `GET /subscriptions/{id}` - Check subscription status
   - Configure webhooks for real-time updates

5. **Handle Allocations**
   - Receive allocation notifications via webhooks
   - Process settlement (outside API scope)

---

## OpenAPI Specification

**Note:** The OpenAPI specification file (YAML/JSON) was not directly downloadable during extraction. The complete API reference has been extracted from the rendered documentation page.

For the official OpenAPI spec file, contact PrimaryBid or access it through the developer portal at:
https://docs.primarybid.fr/api

---

## Quick Links

- [Complete API Reference](api-reference.md) (29.3 KB)
- [Back to Documentation Root](../../README.md)
- [Overview Documentation](../overview/INDEX.md)
- [Glossary](../glossary/INDEX.md)

---

**Last Updated:** 2026-01-12
**API Version:** 2.0
**Total Endpoints:** 7 (6 documented + 1 in full reference)
