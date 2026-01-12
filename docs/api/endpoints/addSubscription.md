# Create Subscription

**Method:** `POST`
**Endpoint:** `/subscription`
**Tag:** Subscriptions

---

## Description

Creates a new subscription to a PrimaryBid offer. This endpoint allows Distribution Partners to submit investor subscriptions for offers that are currently open for subscription.

**Important:** Calling this endpoint multiple times with identical request bodies will create multiple subscription records. Implement deduplication logic on your end to prevent duplicate subscriptions.

## Authentication

Requires one of the following authentication methods:
- `primary-bid-api-secret` header
- `primary-bid-api-subscription` header
- Basic Authentication

## Request

### Headers

```http
Content-Type: application/json
Accept: application/json
primary-bid-api-secret: YOUR_API_SECRET
primary-bid-api-subscription: YOUR_API_SUBSCRIPTION
```

### Request Body Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `offerId` | string | Yes | Reference to the offer (from GET /offer) |
| `amountRequested` | number | Yes | Cash amount requested (max 6 decimal places) |
| `currency` | string | Yes | Currency of the subscription amount |
| `subscriptionCategory` | string | Yes | Category of investor |
| `accountType` | string | Yes | Type of investment account |
| `clientSubscriptionTimestamp` | string | Yes | ISO 8601 timestamp when order was received |
| `subscriptionType` | string | No | *Deprecated* - Type of investment |
| `clientSubscriptionReference` | string | No | Client's internal reference |
| `investorReferenceType` | string | No | Type of investor identifier |
| `investorReference` | string | No | Investor identifier value |
| `isExistingShareholder` | boolean | No | Whether investor is existing shareholder |
| `numExistingShares` | number | No | Number of shares currently held |
| `isIssuerEmployee` | boolean | No | Whether investor is issuer employee |
| `membershipCode` | string | No | Access code for community offerings |
| `residencyOfInvestors` | string | No | ISO country code of investor residency |

### Example Request Body

```json
{
  "offerId": "649c013cff4058787b85a61b",
  "amountRequested": 5000.00,
  "currency": "GBP",
  "subscriptionCategory": "retail",
  "accountType": "general_investment",
  "clientSubscriptionTimestamp": "2023-06-28T10:30:00Z",
  "clientSubscriptionReference": "CLIENT-REF-12345",
  "investorReferenceType": "nino",
  "investorReference": "AB123456C",
  "isExistingShareholder": true,
  "numExistingShares": 1000,
  "isIssuerEmployee": false,
  "membershipCode": "MEMBER123",
  "residencyOfInvestors": "GB"
}
```

### Example cURL Request

```bash
curl --request POST \
  --url 'https://api.primarybid.com/subscription' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION' \
  --data '{
    "offerId": "649c013cff4058787b85a61b",
    "amountRequested": 5000.00,
    "currency": "GBP",
    "subscriptionCategory": "retail",
    "accountType": "general_investment",
    "clientSubscriptionTimestamp": "2023-06-28T10:30:00Z",
    "clientSubscriptionReference": "CLIENT-REF-12345",
    "investorReferenceType": "nino",
    "investorReference": "AB123456C",
    "isExistingShareholder": true,
    "numExistingShares": 1000,
    "isIssuerEmployee": false,
    "residencyOfInvestors": "GB"
  }'
```

## Field Details

### Currency Values

| Value | Description |
|-------|-------------|
| `GBX` | British Pence |
| `GBP` | British Pound |
| `EUR` | Euro |
| `USD` | US Dollar |
| `NOK` | Norwegian Krone |
| `SEK` | Swedish Krona |
| `DKK` | Danish Krone |

### Subscription Categories

| Value | Description |
|-------|-------------|
| `retail` | Private, unqualified investor |
| `professional` | Certified/professional investor |
| `ecp/institutional` | Corporate/institutional investor |

### Account Types

| Value | Description |
|-------|-------------|
| `general_investment` | Standard investment account |
| `tax_efficient` | Tax-advantaged account (ISA, SIPP, etc.) |

### Subscription Types (Deprecated)

Use `subscriptionCategory` instead. If neither is provided, defaults to `professional`.

| Value | Description |
|-------|-------------|
| `xo_qualified` | Execution-only, qualified investor |
| `xo_unqualified` | Execution-only, unqualified investor |
| `discretionary_qualified` | Discretionary investment, qualified investor |
| `discretionary_unqualified` | Discretionary investment, unqualified investor |
| `institutional` | Institutional investor |

### Investor Reference Types

| Value | Description |
|-------|-------------|
| `nino` | National Insurance Number (UK) |
| `lei` | Legal Entity Identifier |
| `identity_card_number` | National ID card number |
| `passport_number` | Passport number |
| `concat` | MiFID II concatenated identifier |
| `ssn` | Social Security Number |
| `other` | Other identifier type |

### clientSubscriptionTimestamp

The timestamp when the order was received by the client. Must be in ISO 8601 format:

```
1994-11-05T13:15:30Z
```

- `T` separates the date (YYYY-MM-DD) from the time (HH:MM:SS)
- `Z` indicates UTC timezone

### Residency Country Codes

ISO 3166-1 alpha-2 country codes (e.g., `GB`, `FR`, `DE`, `US`).

## Response

### Success Response (201 Created)

Returns the created subscription object with server-generated fields.

```json
{
  "id": "64a1b2c3d4e5f6a7b8c9d0e1",
  "offerId": "649c013cff4058787b85a61b",
  "amountRequested": 5000.00,
  "clientSubscriptionReference": "CLIENT-REF-12345",
  "currency": "GBP",
  "investorReferenceType": "nino",
  "investorReference": "AB123456C",
  "subscriptionType": "xo_qualified",
  "status": "accepted",
  "clientSubscriptionTimestamp": "2023-06-28T10:30:00Z",
  "isExistingShareholder": true,
  "numExistingShares": 1000,
  "isIssuerEmployee": false,
  "membershipCode": "MEMBER123",
  "membershipStatus": "verified",
  "subscriptionCategory": "retail",
  "accountType": "general_investment",
  "residencyOfInvestors": "GB"
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique subscription ID generated by PrimaryBid |
| `status` | string | Subscription status: `accepted`, `rejected`, or `cancelled` |
| `membershipStatus` | string | Membership code validation status (if applicable) |

### Membership Status Values

| Value | Description |
|-------|-------------|
| `verified` | Membership code has been validated |
| `pending_checks` | Membership code is being verified |
| `code_not_found` | Membership code was not found |

### Subscription Status Values

| Value | Description |
|-------|-------------|
| `accepted` | Subscription has been accepted |
| `rejected` | Subscription has been rejected (e.g., offer closed, limits exceeded) |
| `cancelled` | Subscription has been cancelled |

### Error Response (400 Bad Request)

```json
{
  "status": 400,
  "message": "Bad Request",
  "errors": [
    {
      "field": "amountRequested",
      "message": "Amount must be within offer limits"
    },
    {
      "field": "offerId",
      "message": "Offer is not open for subscription"
    }
  ]
}
```

### Common Validation Errors

| Error | Description |
|-------|-------------|
| `Offer is not open for subscription` | The offer has closed or is not yet open |
| `Amount exceeds maximum limit` | Subscription amount exceeds hardMaxLimit |
| `Amount below minimum limit` | Subscription amount is below hardMinLimit |
| `Invalid currency` | Currency doesn't match offer's accepted currency |
| `Invalid investor reference` | Investor reference format is invalid |

## Related Endpoints

- [Get All Subscriptions](getAllSubscriptions.md) - Retrieve all subscriptions
- [Get Subscription by ID](getSubscriptionById.md) - Retrieve a specific subscription
- [Cancel Subscription](cancelSubscription.md) - Cancel an existing subscription
- [Get All Offers](getAllOffers.md) - Retrieve available offers

## See Also

- [API Reference](../api-reference.md) - Complete API documentation
- [Authentication](../../overview/authentication.md) - Authentication guide
