# Webhook

Source: https://docs.primarybid.fr/docs/terms/webhook/

---

## Definition

An HTTP callback that allows your system to subscribe to event notifications, such as when offers launch/close and when allocations become available.

## PrimaryBid Context

Webhooks are an efficient way of using the PrimaryBid Connect API to keep investors informed and allow them to sit back without having to repeatedly log in to your platform to check for updates.

## Available Webhook Events

| Event | Description | Trigger |
|-------|-------------|---------|
| `offer_open` | New offer available | Offer opens for subscriptions |
| `offer_closed` | Offer no longer accepting subscriptions | Offer closes (scheduled or early) |
| `allocations_available` | Share allocations finalized | Allocations calculated and ready |

## How Webhooks Work

```
1. Event occurs in PrimaryBid system
2. PrimaryBid sends HTTP POST to your configured endpoint
3. Your system processes the notification
4. Your system returns 2xx response to acknowledge
```

## Webhook Payload Example

```json
{
  "event": "offer_open",
  "timestamp": "2024-01-15T10:00:00Z",
  "data": {
    "offerId": "649c013cff4058787b85a61b",
    "offerType": "ipo",
    "status": "open_for_subscription"
  }
}
```

## Configuration

Webhooks require a separate web service endpoint from you to facilitate data transfer. Contact your PrimaryBid Solutions Engineer to configure webhook endpoints.

## See Also

- [Webhooks Guide](../overview/webhooks.md) - Complete webhook documentation
- [Offer](offer.md) - What triggers offer webhooks
- [Allocation](allocation.md) - What triggers allocation webhooks
- [Glossary Index](INDEX.md) - All terms
