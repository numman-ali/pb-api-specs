# PrimaryBid Connect API - Quick Start Guide

## 5-Minute Overview

### What is PrimaryBid Connect API?

A RESTful API that allows partners to participate in PrimaryBid investment offers. You can:

- ✅ Retrieve offer details
- ✅ Create investor subscriptions
- ✅ Manage subscriptions
- ✅ Receive real-time notifications via webhooks

### API at a Glance

```
Base: HTTPS REST API
Auth: API Keys + IP Whitelist
Format: JSON
Version: 2.0
Endpoints: 7
```

---

## Get Started in 4 Steps

### 1. Get Credentials

Contact: partners@primarybid.com

You'll need:
- API keys (secret + subscription)
- IP addresses whitelisted

### 2. Read Core Docs (15 minutes)

Must-read documents:
1. [Introduction](docs/overview/introduction.md) - 2 min
2. [Authentication](docs/overview/authentication.md) - 3 min
3. [Getting Started](docs/overview/getting-started-1.md) - 10 min

### 3. Test Basic Calls

```bash
# Get all offers
GET /offers
Headers:
  - Authentication: Bearer {your-api-key}

# Get specific offer
GET /offers/{offer-id}

# Create subscription
POST /subscriptions
Body: {
  "offerId": "...",
  "investorId": "...",
  "quantity": 100
}
```

### 4. Implement Webhooks

Configure webhook URL to receive:
- Offer status changes
- Allocation updates
- Subscription confirmations

See: [Webhooks Guide](docs/overview/webhooks.md)

---

## Essential Endpoints

| What You Want | Endpoint | Doc |
|---------------|----------|-----|
| List all offers | `GET /offers` | [→](docs/api/endpoints/getAllOffers.md) |
| Get offer details | `GET /offers/{id}` | [→](docs/api/endpoints/getOfferById.md) |
| Place order | `POST /subscriptions` | [→](docs/api/endpoints/addSubscription.md) |
| Check order status | `GET /subscriptions/{id}` | [→](docs/api/endpoints/getSubscriptionById.md) |
| Cancel order | `DELETE /subscriptions/{id}` | [→](docs/api/endpoints/cancelSubscription.md) |

---

## Key Concepts

**Offer** - An investment opportunity (IPO, bond, follow-on, etc.)

**Subscription** - An investor's order/participation in an offer

**Allocation** - Final share distribution after offer closes

**Webhook** - Real-time notification sent to your system

---

## Common Integration Flow

```
1. Poll or receive webhook → New offer available
2. GET /offers/{id} → Retrieve offer details
3. Display to investors → On your platform
4. POST /subscriptions → Investor places order
5. Webhook notification → Order confirmed
6. Offer closes → Allocation process
7. Webhook notification → Allocation finalized
8. Settlement → (Outside API scope)
```

---

## Important Details

### Authentication

Three methods supported:
- `primary-bid-api-secret` - Main API key
- `primary-bid-api-subscription` - Subscription operations
- `basic` - HTTP Basic Auth

All requests must include authentication.

### Rate Limits

- Requests throttled to prevent abuse
- See [Rate Limits](docs/overview/rate-limits.md) for details
- Implement exponential backoff for retries

### Error Handling

Common HTTP status codes:
- `200` - Success
- `400` - Bad request
- `401` - Unauthorized
- `404` - Not found
- `429` - Rate limit exceeded
- `500` - Server error

See [Error Handling](docs/overview/http-error-codes.md) for complete list.

### Idempotency

POST requests support idempotency keys to prevent duplicate operations.

See [Idempotency](docs/overview/idempotency.md) for implementation.

---

## Documentation Structure

```
docs/
├── overview/          15 guides     [START HERE]
├── api/               Full API ref  [REFERENCE]
└── glossary/          14 terms      [LOOKUP]
```

### Navigation

- **[Complete README](README.md)** - Full documentation guide
- **[Overview Index](docs/overview/INDEX.md)** - All guides
- **[API Index](docs/api/INDEX.md)** - All endpoints
- **[Glossary Index](docs/glossary/INDEX.md)** - All terms

---

## Need Help?

### Documentation

1. **General Questions** → [FAQs](docs/overview/faqs.md)
2. **Technical Terms** → [Glossary](docs/glossary/INDEX.md)
3. **API Details** → [API Reference](docs/api/api-reference.md)
4. **Security** → [Data & Security](docs/overview/data-and-security.md)

### Contact

- **Email:** partners@primarybid.com
- **Website:** https://www.primarybid.com/
- **Developer Portal:** https://docs.primarybid.fr/

---

## Next Steps

### New Integration

1. Read [Introduction](docs/overview/introduction.md)
2. Review [Data Flow](docs/overview/data-flow-overview.md)
3. Follow [Getting Started Guide](docs/overview/getting-started-1.md)
4. Implement [Authentication](docs/overview/authentication.md)
5. Test with [API Reference](docs/api/api-reference.md)

### Existing Integration

1. Check [FAQs](docs/overview/faqs.md) for common issues
2. Review [Performance Guide](docs/overview/connect-api-performance-and-scalability.md)
3. Verify [Security Practices](docs/overview/data-and-security.md)
4. Optimize using [Rate Limits](docs/overview/rate-limits.md) guidance

---

## Cheat Sheet

### Quick Commands

```bash
# Get all offers
curl -H "Authorization: Bearer {key}" https://api.primarybid.com/offers

# Get specific offer
curl -H "Authorization: Bearer {key}" https://api.primarybid.com/offers/{id}

# Create subscription
curl -X POST \
  -H "Authorization: Bearer {key}" \
  -H "Content-Type: application/json" \
  -d '{"offerId":"...","investorId":"...","quantity":100}' \
  https://api.primarybid.com/subscriptions

# Get subscription
curl -H "Authorization: Bearer {key}" https://api.primarybid.com/subscriptions/{id}

# Cancel subscription
curl -X DELETE \
  -H "Authorization: Bearer {key}" \
  https://api.primarybid.com/subscriptions/{id}
```

### Response Format

All responses are JSON:

```json
{
  "data": { ... },
  "meta": {
    "timestamp": "2026-01-12T10:30:00Z",
    "version": "2.0"
  }
}
```

### Pagination

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

---

**Ready to build?** Start with the [Complete README](README.md) or jump to [Getting Started](docs/overview/getting-started-1.md)!
