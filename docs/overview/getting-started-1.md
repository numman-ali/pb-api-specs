# Getting Started

Source: https://docs.primarybid.fr/docs/overview/getting-started-1

---

Take our API for a spin! Send your first PrimaryBid Connect API request. By following a few steps, you can perform an API call and receive a response in less than 3 minutes.

## Step 1: Get Your API Keys

Every call to our API must include a pair of API keys comprised of:

- `primary-bid-api-subscription` - Your subscriber ID
- `primary-bid-api-secret` - Your subscription key

To obtain your credentials, please reach out to your PrimaryBid Solutions Engineer. We'll also need a list of your IP addresses so we can allowlist them (for more details, see the [Authentication](authentication.md) page).

## Step 2: Make Your First Request

Let's assume you'd like to see all current PrimaryBid offers. This means you have to call our **Get all offers** endpoint.

Go to your favourite Command Line Interface (e.g. cURL) and send the following request:

```bash
curl --request GET \
  --url 'https://stagingapi.primarybid.com/offer' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'
```

> **TIP**
>
> For requests in another language, use the right-hand pane on the Get all offers page. Select the language, fill in the authentication fields, and select a server from the Base URL dropdown.

## Step 3: Evaluate the Response

If your request is successful, you receive a **200 OK** response that lists all live offers in JSON format.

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
      "estTargetRaise": null,
      "pressReleaseLink": "",
      "membershipRequired": "no",
      "offeringDocuments": [
        {
          "title": "This is my test admission document",
          "documentUrl": "https://devoffer-assets.primarybid.com/e23_Factsheet.pdf"
        }
      ]
    },
    "textProperties": {
      "legalDisclaimer": "Please read our Risk Warning before subscribing.",
      "title": "",
      "specialInstruction": "These are my test instructions",
      "companyAnnouncements": "This is my test company announcement",
      "useOfProceeds": "This is my test use of proceeds",
      "offerDiscount": "This is my test discount footnote",
      "restriction": "These are my test conditions"
    },
    "issuer": {
      "id": "6400ce97821dacc8b765c405",
      "businessDescriptionText": "Here's another test offer",
      "companyName": "Another Test Offer",
      "exchangeMic": "XLON",
      "ticker": "ATO",
      "sector": "Automobiles & Parts",
      "securityIdentifier": "123456789",
      "fttRequired": false,
      "sellerName": "",
      "issuerType": "company"
    },
    "dates": {
      "offerStartDateTime": "2023-06-28T09:53:29.295Z",
      "offerEndDateTime": "2023-07-03T08:00:00.000Z",
      "lastModifiedOn": "2023-06-28T09:53:29.295Z",
      "admissionDateTime": "2023-06-28T06:00:00.000Z"
    },
    "pricingAndOrderLimits": {
      "acceptedCurrency": "GBP",
      "priceType": "fixed",
      "offerPrice": 1,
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

**Congratulations!** You have just completed your first PrimaryBid Connect API call.

## Next Steps

Now that you've made your first API call, explore more:

- [API Reference](../api/api-reference.md) - Complete endpoint documentation
- [Webhooks](webhooks.md) - Set up real-time notifications
- [Authentication](authentication.md) - Learn more about API security
- [Error Handling](http-error-codes.md) - Handle errors gracefully
