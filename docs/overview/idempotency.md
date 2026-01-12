# Idempotency

Source: https://docs.primarybid.fr/docs/overview/idempotency

---

Our API follows a common industry standard called **idempotency**. Idempotent means that no matter if you make one or multiple successive requests, you receive the same response from the server. The result is different only if the resource data on the server was updated in the meantime.

## GET Endpoints (Idempotent)

`GET` endpoints are idempotent because they read/retrieve information without changing anything in the backend.

Even if you call endpoints like `GET /offer` with multiple identical requests, all responses are the same as the first one you received (assuming no underlying data changes).

### Example

```bash
# First request
curl --request GET \
  --url 'https://api.primarybid.com/offer' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'

# Second identical request returns the same result
curl --request GET \
  --url 'https://api.primarybid.com/offer' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'
```

Both requests return the same list of offers (unless an offer was added, modified, or removed between calls).

## POST Endpoints (Not Idempotent)

Our `POST` methods are **not idempotent** by nature. Calling the `POST /subscription` endpoint more than once with identical request bodies creates a new record each time, with only the IDs created on our side to differentiate them.

### Example of Duplicate Creation

```bash
# First POST - creates subscription with id "abc123"
curl --request POST \
  --url 'https://api.primarybid.com/subscription' \
  --header 'Content-Type: application/json' \
  --data '{"offerId": "649c", "amountRequested": 5000, ...}'

# Response: {"id": "abc123", ...}

# Second identical POST - creates ANOTHER subscription with id "def456"
curl --request POST \
  --url 'https://api.primarybid.com/subscription' \
  --header 'Content-Type: application/json' \
  --data '{"offerId": "649c", "amountRequested": 5000, ...}'

# Response: {"id": "def456", ...}
```

## Preventing Duplicates

If creating duplicate records is not the behavior you need, we suggest adding validation on your end to prevent duplications.

### Recommended Approaches

1. **Track Submission Status** - Maintain a record of successfully submitted subscriptions
2. **Use Client References** - Use the `clientSubscriptionReference` field to track your submissions
3. **Check Before Creating** - Query existing subscriptions before creating new ones
4. **Implement Request Deduplication** - Prevent duplicate submissions at the UI/API layer

### Example: Using Client Reference

```python
def create_subscription_safely(offer_id, amount, client_ref):
    """Create a subscription only if it doesn't already exist."""

    # Check if we've already created a subscription with this reference
    existing = get_subscriptions(offer_id=offer_id)

    for sub in existing:
        if sub.get('clientSubscriptionReference') == client_ref:
            # Already exists - return existing subscription
            return sub

    # Create new subscription
    return create_subscription(
        offer_id=offer_id,
        amount=amount,
        client_subscription_reference=client_ref
    )
```

## See Also

- [Create Subscription](../api/endpoints/addSubscription.md) - Subscription creation endpoint
- [Get All Subscriptions](../api/endpoints/getAllSubscriptions.md) - Query existing subscriptions
- [Error Handling](http-error-codes.md) - Handle duplicate-related errors
