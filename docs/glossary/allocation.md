# Allocation

Source: https://docs.primarybid.fr/docs/terms/allocation/

---

## Definition

The operational process of dividing and assigning new shares to investors, based on the requirements of the company issuing such shares.

## PrimaryBid Context

Occasionally, deals may be oversubscribed, in which case partial allocations will take place. The PrimaryBid Connect API facilitates a streamlined allocation process that instantly alerts your system upon completion, eliminating manual enquiries.

## Allocation Types

| Type | Description |
|------|-------------|
| **Full** | Investor receives all requested shares |
| **Partial** | Investor receives fewer shares than requested (oversubscribed offer) |
| **Zero** | Investor receives no shares (heavily oversubscribed or not eligible) |

## Allocation Timing

| Environment | When Allocations Occur |
|-------------|------------------------|
| **Testing** | Manually triggered by PrimaryBid after test offer closes |
| **Production** | Typically announced the day after the deal closes |

## API Representation

An allocation object contains:

| Field | Description |
|-------|-------------|
| `subscriptionId` | Reference to the original subscription |
| `offerId` | Reference to the associated offer |
| `sharesAllocated` | Number of shares allocated |
| `allocationAmount` | Value of allocated shares |
| `status` | Allocation status |

## Webhook Notification

You can receive real-time allocation notifications via the `allocations_available` webhook event.

## Related Endpoints

- [GET /allocation](../api/api-reference.md) - Retrieve all allocations
- [GET /allocation/{offerId}](../api/api-reference.md) - Retrieve allocations for specific offer

## See Also

- [Offer](offer.md) - Investment opportunities
- [Subscription](subscription.md) - Investor orders
- [Webhook](webhook.md) - Real-time notifications
- [Glossary Index](INDEX.md) - All terms
