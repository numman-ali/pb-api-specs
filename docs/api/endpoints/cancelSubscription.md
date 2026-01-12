# Cancel Subscription

**Method:** `PUT`
**Endpoint:** `/subscription/{subscriptionId}/cancel`
**Tag:** Subscriptions

---

## Description

Cancels an existing subscription by its unique identifier. This endpoint allows Distribution Partners to cancel a previously submitted subscription, provided the offer is still accepting cancellations.

## Authentication

Requires one of the following authentication methods:
- `primary-bid-api-secret` header
- `primary-bid-api-subscription` header
- Basic Authentication

## Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `subscriptionId` | string | Yes | The unique identifier of the subscription to cancel |

## Request

### Headers

```http
Accept: application/json
primary-bid-api-secret: YOUR_API_SECRET
primary-bid-api-subscription: YOUR_API_SUBSCRIPTION
```

### Example cURL Request

```bash
curl --request PUT \
  --url 'https://api.primarybid.com/subscription/64a1b2c3d4e5f6a7b8c9d0e1/cancel' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-secret: YOUR_API_SECRET' \
  --header 'primary-bid-api-subscription: YOUR_API_SUBSCRIPTION'
```

## Response

### Success Response (204 No Content)

The subscription has been successfully cancelled. No response body is returned.

```http
HTTP/1.1 204 No Content
```

### Error Response (400 Bad Request)

Returned when the cancellation request is invalid or cannot be processed.

```json
{
  "status": 400,
  "message": "Bad Request",
  "errors": [
    {
      "field": "subscriptionId",
      "message": "Subscription cannot be cancelled"
    }
  ]
}
```

### Error Response (404 Not Found)

Returned when no subscription matches the provided identifier.

```json
{
  "error": "NotFound",
  "message": "No subscription found matching identifier"
}
```

### Common Error Scenarios

| Scenario | HTTP Status | Description |
|----------|-------------|-------------|
| Subscription already cancelled | 400 | The subscription has already been cancelled |
| Offer closed for cancellations | 400 | The offer no longer accepts cancellations |
| Subscription not found | 404 | No subscription exists with the given ID |
| Unauthorized access | 401 | Invalid or missing authentication |

### Validation Error Response Schema

| Field | Type | Description |
|-------|------|-------------|
| `status` | number | HTTP status code (400) |
| `message` | string | General error message |
| `errors` | array | List of validation errors |

### Validation Error Object

| Field | Type | Description |
|-------|------|-------------|
| `field` | string | The field that caused the error |
| `message` | string | Description of the validation error |

## Cancellation Rules

1. **Timing**: Subscriptions can only be cancelled while the offer is open for subscription
2. **Status**: Only subscriptions with status `accepted` can be cancelled
3. **Finality**: Once cancelled, a subscription cannot be reinstated - a new subscription must be created
4. **Allocations**: Subscriptions that have received allocations may not be cancellable

## Best Practices

1. **Confirm before cancelling**: Always verify the subscription status before attempting cancellation
2. **Handle errors gracefully**: Implement proper error handling for cases where cancellation is not possible
3. **Log cancellations**: Maintain records of cancellation requests for audit purposes
4. **Check offer status**: Verify the offer is still open before attempting cancellation

## Related Endpoints

- [Get Subscription by ID](getSubscriptionById.md) - Verify subscription details before cancelling
- [Get All Subscriptions](getAllSubscriptions.md) - List all subscriptions
- [Create Subscription](addSubscription.md) - Create a new subscription

## See Also

- [API Reference](../api-reference.md) - Complete API documentation
- [Authentication](../../overview/authentication.md) - Authentication guide
