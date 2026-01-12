# Request and Response Formats

Source: https://docs.primarybid.fr/docs/overview/request-and-response-format

---

## Request Format

PrimaryBid Connect API accepts data requests in JSON format. To call an endpoint, you must send an HTTP request with the appropriate headers.

### Required Headers

| Header | Description |
|--------|-------------|
| `Accept` | Must be `application/json` to receive JSON responses |
| `primary-bid-api-subscription` | Your subscriber ID |
| `primary-bid-api-secret` | Your subscription key |

### Example Request

```bash
curl --request GET \
  --url 'https://stagingapi.primarybid.com/offer' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'
```

## Response Format

The response includes a `Content-Type: application/json` header, indicating that the server returns data in JSON format.

### Response Structure

Every response includes:

| Component | Description |
|-----------|-------------|
| **Status Code** | HTTP status code indicating success (2xx) or error (4xx, 5xx) |
| **Response Body** | JSON object or array containing the requested data |

### Success Response Example

A successful `GET /offer` request returns an array of offer objects:

```json
[
  {
    "id": "63f399b2c8f476e28aa2a608",
    "offerType": "ipo",
    "offerSubType": "spac_ipo",
    "details": {
      "status": "closed_for_subscription",
      "countryCode": "GB",
      "type": "ipo",
      "subType": "primary",
      "estTargetRaise": null,
      "pressReleaseLink": "",
      "membershipRequired": "no",
      "offeringDocuments": [
        {
          "title": "Prospectus",
          "documentUrl": "https://primarybid.com/document.pdf"
        }
      ]
    },
    "textProperties": {
      "legalDisclaimer": "The information provided is for general informational purposes only.",
      "title": "Company XYZ IPO",
      "specialInstruction": "Investment instructions here.",
      "companyAnnouncements": "Company announcement details.",
      "useOfProceeds": "Funds will be used for growth initiatives.",
      "offerDiscount": "discount note",
      "restriction": "Terms and conditions apply."
    },
    "issuer": {
      "id": "63f399b1c8f476e28aa2a607",
      "businessDescriptionText": "Company description.",
      "companyName": "Company XYZ",
      "exchangeMic": "XLON",
      "ticker": "XYZ",
      "sector": "Technology",
      "fttRequired": false,
      "sellerName": "",
      "issuerType": "company"
    },
    "dates": {
      "offerStartDateTime": "2023-02-20T16:03:00.164Z",
      "offerEndDateTime": "2023-02-21T16:02:55.120Z",
      "offerEarlyClose": "2023-02-20T16:04:40.290Z",
      "lastModifiedOn": "2023-07-11T10:21:58.544Z",
      "admissionDateTime": "2023-02-21T16:02:55.120Z"
    },
    "pricingAndOrderLimits": {
      "acceptedCurrency": "GBP",
      "priceType": "fixed",
      "offerPrice": 1.90,
      "currency": "GBP",
      "hardMaxLimit": 99999999,
      "hardMinLimit": 1000,
      "discount": 1,
      "discountTo": null,
      "discountFrom": null
    }
  }
]
```

### Error Response Example

4xx responses include a message describing the error:

```json
{
  "status": 400,
  "errors": [
    {
      "property": "amountRequested",
      "messages": [
        "key missing from body",
        "must be greater than zero"
      ]
    }
  ],
  "message": "Bad Request"
}
```

For more details, see the [Error Handling](http-error-codes.md) page.

## Content Types

### Request Content Types

| HTTP Method | Content-Type |
|-------------|--------------|
| GET | Not required (no body) |
| POST | `application/json` |
| PUT | `application/json` |
| DELETE | Not required (no body) |

### Response Content Type

All responses use `Content-Type: application/json`.

## See Also

- [Error Handling](http-error-codes.md) - HTTP status codes and error responses
- [Authentication](authentication.md) - API authentication requirements
- [API Reference](../api/api-reference.md) - Complete endpoint documentation
