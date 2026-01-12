# PrimaryBid Commercial API Reference

**Version:** 2.0
**Base URLs:**
- **Production UK:** `https://api.primarybid.com`
- **Production FR:** `https://api.primarybid.fr`
- **Staging UK:** `https://stagingapi.primarybid.com`
- **Staging FR:** `https://stagingapi.primarybid.fr`

**Content-Type:** `application/json`

---

## Overview

The PrimaryBid Commercial API is a RESTful API that enables Distribution Partners to participate in PrimaryBid investment offers. This API provides endpoints for managing offers, subscriptions, and allocations.

## Authentication

All API requests require authentication using one or more of the following methods:

| Method | Header | Description |
|--------|--------|-------------|
| API Secret | `primary-bid-api-secret` | Secret key provided during onboarding |
| API Subscription | `primary-bid-api-subscription` | Subscription key provided during onboarding |
| Basic Auth | `Authorization: Basic <credentials>` | Base64-encoded username:password |

Additionally, your IP address must be whitelisted by PrimaryBid.

---

## Endpoints

### Offers

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/offer` | [Get all offers](#get-all-offers) |
| `GET` | `/offer/{offerId}` | [Get offer by ID](#get-offer-by-id) |

### Subscriptions

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/subscription` | [Get all subscriptions](#get-all-subscriptions) |
| `POST` | `/subscription` | [Create subscription](#create-subscription) |
| `GET` | `/subscription/{subscriptionId}` | [Get subscription by ID](#get-subscription-by-id) |
| `PUT` | `/subscription/{subscriptionId}/cancel` | [Cancel subscription](#cancel-subscription) |

### Health

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/healthcheck` | [Health check](#health-check) |

---

## Get All Offers

Retrieves all accessible PrimaryBid offers.

```
GET /offer
```

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `modifiedAfter` | string | No | ISO 8601 datetime. Only return offers modified on or after this date. Example: `2020-09-01T12:00:00Z` |
| `offset` | number | No | Starting index for pagination. Example: `0` |
| `limit` | number | No | Maximum number of offers to return. Example: `10` |

### Example Request

```bash
curl --request GET \
  --url 'https://api.primarybid.com/offer?modifiedAfter=2020-09-01T12:00:00Z&limit=10' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

### Response `200 OK`

```json
[
  {
    "id": "649c013cff4058787b85a61b",
    "offerType": "primary_placing",
    "offerSubType": "company_placing",
    "details": {
      "status": "open_for_subscription",
      "countryCode": "GB",
      "type": "follow_on",
      "subType": "primary",
      "estTargetRaise": 1000000000,
      "pressReleaseLink": "https://example.com/press-release",
      "membershipRequired": "no",
      "offeringDocuments": [
        {
          "title": "Admission Document",
          "documentUrl": "https://example.com/document.pdf"
        }
      ]
    },
    "textProperties": {
      "legalDisclaimer": "Please read our Risk Warning before subscribing.",
      "title": "Company XYZ Placing",
      "specialInstruction": "Instructions for investors",
      "companyAnnouncements": "Recent company announcements",
      "useOfProceeds": "Funds will be used for expansion",
      "offerDiscount": "5% discount to market price",
      "restriction": "UK investors only"
    },
    "issuer": {
      "id": "6400ce97821dacc8b765c405",
      "businessDescriptionText": "Company description",
      "companyName": "Company XYZ",
      "exchangeMic": "XLON",
      "ticker": "XYZ",
      "sector": "Technology",
      "securityIdentifier": "GB0032125487",
      "fttRequired": false,
      "sellerName": "",
      "issuerType": "company"
    },
    "dates": {
      "offerStartDateTime": "2023-06-28T09:00:00.000Z",
      "offerEndDateTime": "2023-07-03T17:00:00.000Z",
      "lastModifiedOn": "2023-06-28T09:00:00.000Z",
      "admissionDateTime": "2023-07-05T08:00:00.000Z"
    },
    "pricingAndOrderLimits": {
      "acceptedCurrency": "GBP",
      "priceType": "fixed",
      "offerPrice": 1.50,
      "currency": "GBP",
      "hardMaxLimit": 999999,
      "hardMinLimit": 100,
      "discount": 5,
      "discountTo": null,
      "discountFrom": null
    }
  }
]
```

### Response Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique offer identifier |
| `offerType` | enum | `primary`, `secondary`, `ipo`, `fixed_income` |
| `offerSubType` | enum | `company_placing`, `investment_trust`, `blocks`, `company_ipo`, `investment_trust_ipo`, `corporate_bond`, `government_bond` |
| `details` | object | Offer details (see [OfferDetails](#offerdetails-schema)) |
| `textProperties` | object | Text content for display |
| `issuer` | object | Issuer/company information |
| `dates` | object | Key dates for the offer |
| `pricingAndOrderLimits` | object | Pricing and order constraints |

### Error Response `400 Bad Request`

```json
{
  "error": "ValidationError",
  "message": "Invalid query parameters",
  "validationErrors": ["modifiedAfter must be a valid ISO 8601 date"]
}
```

---

## Get Offer by ID

Retrieves a specific offer by its unique identifier.

```
GET /offer/{offerId}
```

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offerId` | string | Yes | The unique identifier of the offer |

### Example Request

```bash
curl --request GET \
  --url 'https://api.primarybid.com/offer/649c013cff4058787b85a61b' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

### Response `200 OK`

Returns a single offer object (same schema as Get All Offers).

### Error Response `404 Not Found`

```json
{
  "error": "NotFound",
  "message": "Offer not found"
}
```

---

## Get All Subscriptions

Retrieves all subscriptions accessible to the authenticated user.

```
GET /subscription
```

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offerId` | string | No | Filter subscriptions by offer ID |
| `modifiedAfter` | string | No | ISO 8601 datetime filter |
| `offset` | number | No | Starting index for pagination |
| `limit` | number | No | Maximum number of results |

### Example Request

```bash
curl --request GET \
  --url 'https://api.primarybid.com/subscription?offerId=649c013cff4058787b85a61b' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

### Response `200 OK`

```json
[
  {
    "id": "64a1b2c3d4e5f6a7b8c9d0e1",
    "offerId": "649c013cff4058787b85a61b",
    "status": "confirmed",
    "investorId": "investor-123",
    "quantity": 1000,
    "amount": 1500.00,
    "currency": "GBP",
    "createdAt": "2023-07-01T10:30:00.000Z",
    "updatedAt": "2023-07-01T10:35:00.000Z"
  }
]
```

### Response Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique subscription identifier |
| `offerId` | string | Associated offer ID |
| `status` | enum | `pending`, `confirmed`, `cancelled`, `allocated` |
| `investorId` | string | Partner's investor identifier |
| `quantity` | number | Number of shares/units requested |
| `amount` | number | Total value in specified currency |
| `currency` | string | Currency code (GBP, EUR, USD) |
| `createdAt` | string | ISO 8601 creation timestamp |
| `updatedAt` | string | ISO 8601 last update timestamp |

---

## Create Subscription

Creates a new subscription for an open offer.

```
POST /subscription
```

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `offerId` | string | Yes | The offer to subscribe to |
| `investorId` | string | Yes | Partner's unique investor identifier |
| `quantity` | number | Yes | Number of shares/units to subscribe for |
| `idempotencyKey` | string | No | Unique key to prevent duplicate submissions |

### Example Request

```bash
curl --request POST \
  --url 'https://api.primarybid.com/subscription' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION' \
  --data '{
    "offerId": "649c013cff4058787b85a61b",
    "investorId": "investor-123",
    "quantity": 1000,
    "idempotencyKey": "unique-request-id-123"
  }'
```

### Response `201 Created`

```json
{
  "id": "64a1b2c3d4e5f6a7b8c9d0e1",
  "offerId": "649c013cff4058787b85a61b",
  "status": "pending",
  "investorId": "investor-123",
  "quantity": 1000,
  "amount": 1500.00,
  "currency": "GBP",
  "createdAt": "2023-07-01T10:30:00.000Z"
}
```

### Error Response `400 Bad Request`

```json
{
  "error": "ValidationError",
  "message": "Invalid subscription request",
  "validationErrors": [
    "quantity must be greater than minimum order limit",
    "offer is not open for subscription"
  ]
}
```

---

## Get Subscription by ID

Retrieves a specific subscription by its identifier.

```
GET /subscription/{subscriptionId}
```

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `subscriptionId` | string | Yes | Unique subscription identifier |

### Example Request

```bash
curl --request GET \
  --url 'https://api.primarybid.com/subscription/64a1b2c3d4e5f6a7b8c9d0e1' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

### Response `200 OK`

Returns a single subscription object (same schema as Get All Subscriptions).

---

## Cancel Subscription

Cancels an existing subscription. Only pending subscriptions can be cancelled.

```
DELETE /subscription/{subscriptionId}
```

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `subscriptionId` | string | Yes | Unique subscription identifier |

### Example Request

```bash
curl --request DELETE \
  --url 'https://api.primarybid.com/subscription/64a1b2c3d4e5f6a7b8c9d0e1' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

### Response `200 OK`

```json
{
  "id": "64a1b2c3d4e5f6a7b8c9d0e1",
  "status": "cancelled",
  "cancelledAt": "2023-07-01T11:00:00.000Z"
}
```

### Error Response `400 Bad Request`

```json
{
  "error": "InvalidOperation",
  "message": "Cannot cancel subscription with status 'allocated'"
}
```

---

## Health Check

Retrieves the health status and availability of the API.

```
GET /healthcheck
```

### Example Request

```bash
curl --request GET \
  --url 'https://api.primarybid.com/healthcheck' \
  --header 'Accept: application/json'
```

### Response `200 OK`

```json
{
  "status": "healthy",
  "timestamp": "2023-07-01T12:00:00.000Z",
  "version": "2.0"
}
```

---

## Data Schemas

### OfferDetails Schema

```json
{
  "status": "open_for_subscription",
  "countryCode": "GB",
  "type": "follow_on",
  "subType": "primary",
  "estTargetRaise": 1000000000,
  "pressReleaseLink": "https://example.com/press",
  "membershipRequired": "no",
  "offeringDocuments": [
    {
      "title": "Document Title",
      "documentUrl": "https://example.com/doc.pdf"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | enum | `open_for_subscription`, `closed_for_subscription`, `cancelled` |
| `countryCode` | string | ISO 3166-1 alpha-2 country code |
| `type` | string | Offer type classification |
| `subType` | string | Offer subtype classification |
| `estTargetRaise` | number | Estimated target raise amount |
| `pressReleaseLink` | string | URL to press release |
| `membershipRequired` | enum | `yes`, `no` |
| `offeringDocuments` | array | Array of document objects |

### OfferIssuer Schema

```json
{
  "id": "6400ce97821dacc8b765c405",
  "businessDescriptionText": "Company description",
  "companyName": "Company XYZ",
  "exchangeMic": "XLON",
  "ticker": "XYZ",
  "sector": "Technology",
  "securityIdentifier": "GB0032125487",
  "fttRequired": false,
  "sellerName": "",
  "issuerType": "company"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique issuer identifier |
| `companyName` | string | Legal company name |
| `exchangeMic` | string | Market Identifier Code (MIC) |
| `ticker` | string | Stock ticker symbol |
| `sector` | string | Industry sector |
| `securityIdentifier` | string | ISIN or other security identifier |
| `fttRequired` | boolean | Financial Transaction Tax required |
| `issuerType` | enum | `company`, `investment_trust` |

### OfferDates Schema

```json
{
  "offerStartDateTime": "2023-06-28T09:00:00.000Z",
  "offerEndDateTime": "2023-07-03T17:00:00.000Z",
  "offerEarlyClose": null,
  "lastModifiedOn": "2023-06-28T09:00:00.000Z",
  "admissionDateTime": "2023-07-05T08:00:00.000Z"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `offerStartDateTime` | string | ISO 8601 offer opening time |
| `offerEndDateTime` | string | ISO 8601 offer closing time |
| `offerEarlyClose` | string | ISO 8601 early close time (if applicable) |
| `lastModifiedOn` | string | ISO 8601 last modification time |
| `admissionDateTime` | string | ISO 8601 expected admission to trading |

### OfferPricing Schema

```json
{
  "acceptedCurrency": "GBP",
  "priceType": "fixed",
  "offerPrice": 1.50,
  "currency": "GBP",
  "hardMaxLimit": 999999,
  "hardMinLimit": 100,
  "discount": 5,
  "discountTo": null,
  "discountFrom": null
}
```

| Field | Type | Description |
|-------|------|-------------|
| `acceptedCurrency` | string | Currency for orders (GBP, EUR, USD) |
| `priceType` | enum | `fixed`, `range`, `at_market` |
| `offerPrice` | number | Price per share/unit |
| `currency` | string | Price currency |
| `hardMaxLimit` | number | Maximum order quantity |
| `hardMinLimit` | number | Minimum order quantity |
| `discount` | number | Discount percentage (if applicable) |

---

## HTTP Status Codes

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Request successful |
| `201` | Created | Resource created successfully |
| `400` | Bad Request | Invalid request parameters |
| `401` | Unauthorized | Authentication failed |
| `403` | Forbidden | Insufficient permissions |
| `404` | Not Found | Resource not found |
| `409` | Conflict | Resource conflict (e.g., duplicate) |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Server error |

---

## Rate Limiting

The API implements rate limiting to ensure fair usage:

- **Standard limit:** 100 requests per minute
- **Burst limit:** 10 requests per second

When rate limited, you'll receive a `429` response with headers indicating reset time.

---

## Pagination

List endpoints support pagination using `offset` and `limit` parameters:

```bash
# Get first 10 results
GET /offer?offset=0&limit=10

# Get next 10 results
GET /offer?offset=10&limit=10
```

---

## Changelog

### Version 2.0
- Current stable version
- OpenAPI 3.0 specification
- Enhanced subscription management
- Improved error responses

---

**Documentation Source:** https://docs.primarybid.fr/api
**Contact:** partners@primarybid.com
