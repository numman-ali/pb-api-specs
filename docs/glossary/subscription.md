# Subscription

Source: https://docs.primarybid.fr/docs/terms/subscription/

---

## Definition

A firm intention where an investor commits to invest in a financial instrument before the closing of an offer.

## PrimaryBid Context

Subscriptions represent investor orders placed through your platform. To provide a consistent experience, you can seamlessly extend your flows by submitting these subscriptions directly to the PrimaryBid Connect API.

## Subscription Lifecycle

```
1. Offer Opens → 2. Investor Subscribes → 3. Offer Closes → 4. Allocation
```

| Status | Description |
|--------|-------------|
| `accepted` | Subscription successfully received |
| `cancelled` | Subscription cancelled by investor or system |
| `allocated` | Shares allocated after offer closes |

## API Representation

A subscription object contains:

| Field | Description |
|-------|-------------|
| `id` | Unique subscription identifier |
| `offerId` | Reference to the associated offer |
| `amountRequested` | Investment amount in offer currency |
| `status` | Current subscription status |
| `investorDetails` | Investor information |
| `createdAt` | Timestamp of subscription creation |

## Related Endpoints

- [GET /subscription](../api/endpoints/getAllSubscriptions.md) - Retrieve all subscriptions
- [POST /subscription](../api/endpoints/addSubscription.md) - Create new subscription
- [GET /subscription/{subscriptionId}](../api/endpoints/getSubscriptionById.md) - Retrieve specific subscription
- [PUT /subscription/{subscriptionId}/cancel](../api/endpoints/cancelSubscription.md) - Cancel subscription

## See Also

- [Offer](offer.md) - Investment opportunities
- [Allocation](allocation.md) - Final share distribution
- [Glossary Index](INDEX.md) - All terms
