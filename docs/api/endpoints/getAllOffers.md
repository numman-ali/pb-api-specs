# Get All Offers

**Method:** `GET`
**Endpoint:** `/offer`
**Tag:** Offers

---

## Description

Retrieves all accessible PrimaryBid offers. This endpoint returns a list of offers that are available to the authenticated partner, including offers that are open for subscription, closed, or in other states.

## Authentication

Requires one of the following authentication methods:
- `primary-bid-api-secret` header
- `primary-bid-api-subscription` header
- Basic Authentication

## Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `modifiedAfter` | string | No | - | ISO 8601 datetime. Only return offers modified on or after this date. Recommended for polling for new offers. |
| `offset` | integer | No | `0` | Starting index for pagination |
| `limit` | integer | No | `20` | Maximum number of offers to return per request |

### Parameter Details

#### modifiedAfter

Format: ISO 8601 datetime (e.g., `2020-09-01T12:00:00Z`)

- `T` separates the date (YYYY-MM-DD) from the time (HH:MM:SS)
- `Z` indicates Coordinated Universal Time (UTC)

**Recommended usage:** Use this parameter to poll for new or updated offers rather than fetching all offers repeatedly.

#### Pagination

Use `offset` and `limit` together for pagination:

```
# First page
GET /offer?offset=0&limit=10

# Second page
GET /offer?offset=10&limit=10

# Third page
GET /offer?offset=20&limit=10
```

## Request

### Headers

```http
Accept: application/json
primary-bid-api-secret: YOUR_API_SECRET
primary-bid-api-subscription: YOUR_API_SUBSCRIPTION
```

### Example cURL Request

```bash
curl --request GET \
  --url 'https://api.primarybid.com/offer?modifiedAfter=2020-09-01T12:00:00Z&limit=10' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

## Response

### Success Response (200 OK)

Returns an array of offer objects.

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

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique offer identifier |
| `offerType` | string | Yes | Type of offering: `primary`, `secondary`, `ipo`, `fixed_income` |
| `offerSubType` | string | Yes | Subtype: `company_placing`, `investment_trust`, `blocks`, `company_ipo`, `investment_trust_ipo`, `corporate_bond`, `government_bond` |
| `details` | object | Yes | Offer details object |
| `textProperties` | object | Yes | Display text properties |
| `issuer` | object | Yes | Issuer information |
| `dates` | object | Yes | Important dates |
| `pricingAndOrderLimits` | object | Yes | Pricing and order constraints |

### Offer Types

| Value | Description |
|-------|-------------|
| `primary` | Primary offering (new shares) |
| `secondary` | Secondary offering (existing shares) |
| `ipo` | Initial Public Offering |
| `fixed_income` | Bond or fixed income instrument |

### Offer Status Values

| Value | Description |
|-------|-------------|
| `open_for_subscription` | Offer is accepting subscriptions |
| `closed_for_subscription` | Offer has closed |
| `cancelled` | Offer was cancelled |

### Error Response (400 Bad Request)

```json
{
  "error": "ValidationError",
  "message": "Invalid query parameters",
  "validationErrors": [
    "modifiedAfter must be a valid ISO 8601 date"
  ]
}
```

### Error Response (401 Unauthorized)

```json
{
  "error": "Unauthorized",
  "message": "Invalid or missing authentication credentials"
}
```

## Related Endpoints

- [Get Offer by ID](getOfferById.md) - Retrieve a specific offer
- [Create Subscription](addSubscription.md) - Subscribe to an offer

## See Also

- [API Reference](../api-reference.md) - Complete API documentation
- [Authentication](../../overview/authentication.md) - Authentication guide
- [Pagination](../../overview/pagination.md) - Pagination guide
