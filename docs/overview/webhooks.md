# Webhooks

Source: https://docs.primarybid.fr/docs/overview/webhooks

---

We recommend the use of our webhooks to notify API clients of specific events.

> **NOTE**
>
> These webhooks can only be enabled and updated by a Solutions Engineer.

## Available Webhooks

There are three distinct webhooks available:

| Webhook | Description |
|---------|-------------|
| **Offer Open** | Indicates when a PrimaryBid Offer has been made live and inbound subscriptions will be accepted for the given offer open time period |
| **Offer Closed** | Indicates when a PrimaryBid Offer has been closed and subscriptions will no longer be accepted |
| **Allocations Available** | Indicates when PrimaryBid Allocations have been finalised. This webhook includes all allocations at the record level within a single payload, or just their total number in the `allocationCount` field |

## Webhook URLs

The URLs used for the webhook callback can be:
- A single URL for all webhooks
- Multiple URLs (e.g., one for Offers, another for Allocations)
- Any combination in-between

### Event Type Header

Where common webhook URLs are used, the webhook type will be determined by an HTTP header:

```http
primary-bid-event-type: <event_type>
```

| Event Type | Description |
|------------|-------------|
| `offer_open` | Offer has opened for subscriptions |
| `offer_closed` | Offer has closed |
| `allocation_available` | Allocations are available |

### Environment Configuration

Webhook configuration is defined per user, per environment. For example, a different set of webhook URLs can be set up for different environments (staging or production).

## Authentication

PrimaryBid can support the following authentication methods when setting up webhook callbacks:

- **OAuth 2.0**
- **Basic Authentication**
- **API Keys**

The chosen authentication method will be used for all webhook callbacks.

In some cases, different authentication methods can be used for different environments, as we provide Partners with two sets of API client accounts.

## Request Body

Each PrimaryBid webhook contains a JSON body with an equivalent message received from the response of the respective REST service.

| Webhook | Equivalent REST Endpoint |
|---------|-------------------------|
| Offer Open | `GET /offer/{offerId}` |
| Offer Closed | `GET /offer/{offerId}` |
| Allocations Available | `GET /allocation/{offerId}` |

### Example Webhook Payload

```json
{
  "id": "63e4d17c735742fee313608f",
  "offerType": "ipo",
  "offerSubType": "investment_trust_ipo",
  "details": {
    "status": "closed_for_subscription",
    "countryCode": "GB",
    "type": "ipo",
    "subType": "primary",
    "estTargetRaise": 1000000000,
    "pressReleaseLink": "",
    "membershipRequired": "no",
    "offeringDocuments": []
  },
  "textProperties": {
    "legalDisclaimer": "Please read our Risk Warning before subscribing.",
    "title": "",
    "specialInstruction": "test",
    "companyAnnouncements": "test",
    "useOfProceeds": "test",
    "offerDiscount": null,
    "restriction": "test"
  },
  "issuer": {
    "id": "632d96b32b57bc41a6bc4cb5",
    "businessDescriptionText": "test",
    "companyName": "StagingRegression0802",
    "exchangeMic": "XLON",
    "ticker": "SR",
    "sector": "Automobiles & Parts",
    "securityIdentifier": "GB0032125487",
    "fttRequired": false,
    "sellerName": "",
    "issuerType": "company"
  },
  "dates": {
    "offerStartDateTime": "2023-02-09T11:06:31.926Z",
    "offerEndDateTime": "2023-02-10T10:55:00.000Z",
    "offerEarlyClose": "2023-02-09T11:45:12.660Z",
    "lastModifiedOn": "2023-07-12T15:41:22.651Z",
    "admissionDateTime": "2023-02-10T10:56:00.000Z"
  },
  "pricingAndOrderLimits": {
    "acceptedCurrency": "GBP",
    "priceType": "fixed",
    "offerPrice": 0.01,
    "currency": "GBP",
    "hardMaxLimit": 999999,
    "hardMinLimit": 1,
    "discount": 0,
    "discountTo": null,
    "discountFrom": null
  }
}
```

## Best Practices

### Allocation Webhooks

We allow each Partner to decide if they prefer:

1. **Full Payload** - A single payload webhook with all allocation records
2. **Notification Only** - A notification with just the allocation count, requiring subsequent polling

For the notification-only format, the webhook includes:

```json
{
  "offerId": "string",
  "price": 1.50,
  "priceCurrency": "GBP",
  "allocationCount": 150,
  "issuer": {
    "securityIdentifier": "GB0032125487"
  },
  "dates": {
    "admissionDateTime": "2023-07-05T08:00:00.000Z"
  }
}
```

After receiving this notification, poll the `GET /allocation` endpoint to retrieve the full allocation details.

> **TIP**
>
> You may request that PrimaryBid change your webhook configuration to exclude raw allocation records.

## Sandbox Testing

You can test webhooks using the Sandbox tools within the Connect App.

### Testing Steps

1. Create a test offer in the Sandbox
2. Select the offer in the dropdown to trigger offer states
3. View the results in the Webhook logs

This is especially helpful when you want to test your integration with the Connect API.

## See Also

- [API Reference](../api/api-reference.md) - Complete endpoint documentation
- [Pagination](pagination.md) - Pagination for retrieving allocations
- [Authentication](authentication.md) - Authentication methods
