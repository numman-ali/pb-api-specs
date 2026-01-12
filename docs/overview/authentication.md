# Authentication

Source: https://docs.primarybid.fr/docs/overview/authentication

---

## Overview

Inbound requests directed to all PrimaryBid Connect API services and endpoints are governed through the following authentication methods:

- **API Keys** - A set of credentials provided by PrimaryBid to Partners
- **IP Allowlisting** - A list of IP addresses/ranges provided by Partners to PrimaryBid

Requests without either authentication method will result in an error.

## Creating an API Key

The PrimaryBid Connect API is self-serve. You can create and manage your API Keys via the Connect App.

### Steps to Create a Key

1. Within the Connect App, click on your account icon
2. Select "Manage API keys"
3. This page will display all of your active API keys
4. Click the "Add API key" button to open the creation modal

### Key Configuration

Give the key a label to help identify it later, and select a role to define the level of access:

| Role | Description |
|------|-------------|
| **Deal Partner** | Can read offers and manage subscriptions |
| **Offer Partner** | Can only read offers |

Once you've created the key, a **Subscriber ID** and **Subscription Key** will be generated.

## Using API Keys

Include the following headers in all API requests:

```http
primary-bid-api-subscription: YOUR_SUBSCRIBER_ID
primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY
```

### Example Request

```bash
curl --request GET \
  --url 'https://api.primarybid.com/offer' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'
```

## Important Notes

> **INFO**
>
> Make a note of your Subscription Key. Once you close the modal, you will not be able to retrieve it again. If you lose the key, you'll have to generate a new one.

> **WARNING**
>
> Incorrectly configured keys will result in the endpoint returning a **403 Forbidden** error response code.

For more information please refer to [Error Handling](http-error-codes.md).

## See Also

- [Getting Started](getting-started-1.md) - Quick start guide
- [Error Handling](http-error-codes.md) - HTTP error codes reference
- [Rate Limits](rate-limits.md) - API rate limiting information
