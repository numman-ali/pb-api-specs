# Get Offer By ID

**Method:** `GET`
**Endpoint:** `/offer/{offerId}`
**Tag:** Offers

---

## Description

Retrieves a specific PrimaryBid offer by its unique identifier. Returns complete offer details including issuer information, pricing, dates, and subscription limits.

## Authentication

Requires one of the following authentication methods:
- `primary-bid-api-secret` header
- `primary-bid-api-subscription` header
- Basic Authentication

## Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offerId` | string | Yes | The unique identifier of the offer to retrieve |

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
  --url 'https://api.primarybid.com/offer/649c013cff4058787b85a61b' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

## Response

### Success Response (200 OK)

Returns a single offer object with full details.

```json
{
  "id": "649c013cff4058787b85a61b",
  "offerType": "ipo",
  "offerSubType": "company_placing",
  "details": {
    "countryCode": "GB",
    "estTargetRaise": 1000000000,
    "status": "open_for_subscription",
    "type": "ipo",
    "subType": "primary",
    "pressReleaseLink": "https://example.com/press-release",
    "landingPageLink": "https://backmarket.primarybid",
    "membershipRequired": "Optional",
    "offeringDocuments": [
      {
        "title": "Prospectus",
        "documentUrl": "https://example.com/prospectus.pdf"
      }
    ]
  },
  "textProperties": {
    "legalDisclaimer": "Please read our Risk Warning before subscribing.",
    "specialInstruction": "Instructions for investors",
    "restriction": "UK investors only",
    "offerDiscount": "5% discount to market price",
    "priceless": "",
    "useOfProceeds": "Funds will be used for expansion",
    "title": "Company XYZ IPO",
    "companyAnnouncements": "Recent company announcements",
    "keyInformation": "Key information for investors"
  },
  "pricingAndOrderLimits": {
    "priceType": "fixed",
    "offerPrice": 1.50,
    "minimumPrice": 1.40,
    "maximumPrice": 1.60,
    "discountFrom": 0,
    "discountTo": 0,
    "discount": 5,
    "currency": "GBX",
    "hardMaxLimit": 999999,
    "hardMinLimit": 100,
    "acceptedCurrency": "GBP"
  },
  "dates": {
    "offerStartDateTime": "2023-06-28T09:00:00.000Z",
    "offerEndDateTime": "2023-07-03T17:00:00.000Z",
    "offerEarlyClose": "2023-07-02T12:00:00.000Z",
    "lastModifiedOn": "2023-06-28T09:00:00.000Z",
    "admissionDateTime": "2023-07-05T08:00:00.000Z"
  },
  "issuer": {
    "companyName": "Company XYZ",
    "businessDescriptionText": "A technology company specializing in...",
    "sector": "Technology",
    "ticker": "XYZ",
    "exchangeMic": "XLON",
    "sellerName": "",
    "fttRequired": true,
    "securityIdentifier": "GB0032125487"
  }
}
```

### Response Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique offer identifier |
| `offerType` | string | Yes | Type of offering (see Offer Types below) |
| `offerSubType` | string | Yes | Subtype of the offer (see Offer Subtypes below) |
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

### Offer Subtypes

| Value | Description |
|-------|-------------|
| `company_placing` | Standard company placing |
| `investment_trust` | Investment trust offering |
| `blocks` | Block trade |
| `company_ipo` | Company IPO |
| `investment_trust_ipo` | Investment trust IPO |
| `corporate_bond` | Corporate bond offering |
| `government_bond` | Government bond offering |

### Details Object

| Field | Type | Description |
|-------|------|-------------|
| `countryCode` | string | ISO country code (e.g., "GB") |
| `estTargetRaise` | number | Estimated target raise amount |
| `status` | string | Offer status (see Status Values) |
| `type` | string | Offer type |
| `subType` | string | Offer subtype |
| `pressReleaseLink` | string | URL to press release |
| `landingPageLink` | string | URL to landing page |
| `membershipRequired` | string | Membership requirement ("Optional", "Required", "No") |
| `offeringDocuments` | array | List of offering documents |

### Pricing and Order Limits Object

| Field | Type | Description |
|-------|------|-------------|
| `priceType` | string | Price type: `fixed` or `range` |
| `offerPrice` | number | Fixed offer price (when priceType is "fixed") |
| `minimumPrice` | number | Minimum price (when priceType is "range") |
| `maximumPrice` | number | Maximum price (when priceType is "range") |
| `discount` | number | Discount percentage |
| `discountFrom` | number | Lower bound of discount range |
| `discountTo` | number | Upper bound of discount range |
| `currency` | string | Price currency (GBX, GBP, EUR, etc.) |
| `acceptedCurrency` | string | Currency accepted for subscriptions |
| `hardMaxLimit` | number | Maximum subscription amount |
| `hardMinLimit` | number | Minimum subscription amount |

### Dates Object

| Field | Type | Description |
|-------|------|-------------|
| `offerStartDateTime` | string | ISO 8601 datetime when offer opens |
| `offerEndDateTime` | string | ISO 8601 datetime when offer closes |
| `offerEarlyClose` | string | ISO 8601 datetime for potential early close |
| `lastModifiedOn` | string | ISO 8601 datetime of last modification |
| `admissionDateTime` | string | ISO 8601 datetime of admission to trading |

### Issuer Object

| Field | Type | Description |
|-------|------|-------------|
| `companyName` | string | Name of the issuing company |
| `businessDescriptionText` | string | Description of the company's business |
| `sector` | string | Industry sector |
| `ticker` | string | Stock ticker symbol |
| `exchangeMic` | string | Market Identifier Code (e.g., "XLON") |
| `sellerName` | string | Name of seller (for secondary offerings) |
| `fttRequired` | boolean | Whether Financial Transaction Tax applies |
| `securityIdentifier` | string | ISIN or other security identifier |

### Error Response (400 Bad Request)

```json
{
  "error": "ValidationError",
  "message": "Invalid offer identifier format",
  "validationErrors": [
    "offerId must be a valid MongoDB ObjectId"
  ]
}
```

### Error Response (404 Not Found)

Returned when no offer matches the provided identifier.

```json
{
  "error": "NotFound",
  "message": "No offer found matching identifier"
}
```

## Related Endpoints

- [Get All Offers](getAllOffers.md) - Retrieve all accessible offers
- [Create Subscription](addSubscription.md) - Subscribe to an offer

## See Also

- [API Reference](../api-reference.md) - Complete API documentation
- [Authentication](../../overview/authentication.md) - Authentication guide
