# Pagination

Source: https://docs.primarybid.fr/docs/overview/pagination

---

To allow our API partners to efficiently retrieve higher volumes of data, we support pagination for offers, subscriptions, and allocations. This means we divide a large set of data into smaller, manageable batches. Instead of retrieving all the data in a single response, the API returns a subset and users can subsequently request additional pages.

## When to Use Pagination

Pagination is particularly useful when:

- Retrieving large numbers of allocations after an offer closes
- Polling for subscriptions across multiple offers
- Fetching historical offer data

> **TIP**
>
> Partners can request to receive an allocation webhook without a payload, in a "notification" format that only indicates the allocation count. They can then poll the `GET /allocation` endpoint with pagination parameters to retrieve the data.

## Query Parameters

We implement **offset-based pagination** using two parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | integer | The maximum number of entries to return. If you enter a value that exceeds the maximum, the default limit is applied. |
| `offset` | integer | The starting point (index of the first item to return). We use zero-based offset, so `0` returns the first item. |

### Default Behavior

Passing no parameters will return all records up to the maximum limit, depending on which endpoint you're calling (offers, subscriptions, or allocations).

## Pagination Examples

### Basic Pagination

```bash
# First page: items 0-99 (100 items)
curl --request GET \
  --url 'https://api.primarybid.com/allocation/649c013cff4058787b85a61b?limit=100&offset=0' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'

# Second page: items 100-199 (100 items)
curl --request GET \
  --url 'https://api.primarybid.com/allocation/649c013cff4058787b85a61b?limit=100&offset=100' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'

# Third page: items 200-299 (100 items)
curl --request GET \
  --url 'https://api.primarybid.com/allocation/649c013cff4058787b85a61b?limit=100&offset=200' \
  --header 'Accept: application/json' \
  --header 'primary-bid-api-subscription: YOUR_SUBSCRIBER_ID' \
  --header 'primary-bid-api-secret: YOUR_SUBSCRIPTION_KEY'
```

### Pagination Pattern

| Page | Offset | Limit | Items Returned |
|------|--------|-------|----------------|
| 1 | 0 | 100 | 1-100 |
| 2 | 100 | 100 | 101-200 |
| 3 | 200 | 100 | 201-300 |
| n | (n-1) × limit | 100 | varies |

## Implementation Example

### Python

```python
def get_all_allocations(offer_id, headers, page_size=100):
    """Retrieve all allocations for an offer using pagination."""
    all_allocations = []
    offset = 0

    while True:
        url = f"https://api.primarybid.com/allocation/{offer_id}"
        params = {"limit": page_size, "offset": offset}

        response = requests.get(url, headers=headers, params=params)
        response.raise_for_status()

        allocations = response.json()

        if not allocations:
            break  # No more data

        all_allocations.extend(allocations)

        if len(allocations) < page_size:
            break  # Last page

        offset += page_size

    return all_allocations
```

### JavaScript

```javascript
async function getAllAllocations(offerId, headers, pageSize = 100) {
  const allAllocations = [];
  let offset = 0;

  while (true) {
    const url = `https://api.primarybid.com/allocation/${offerId}?limit=${pageSize}&offset=${offset}`;

    const response = await fetch(url, { headers });
    const allocations = await response.json();

    if (!allocations.length) break;

    allAllocations.push(...allocations);

    if (allocations.length < pageSize) break;

    offset += pageSize;
  }

  return allAllocations;
}
```

## Best Practices

1. **Use Reasonable Page Sizes** - A page size of 100-500 items typically provides a good balance between request overhead and data volume.

2. **Handle Empty Responses** - When the response returns an empty array or fewer items than requested, you've reached the last page.

3. **Implement Error Handling** - Handle potential errors for each page request, especially for long-running pagination operations.

4. **Consider Rate Limits** - When paginating through large datasets, be mindful of [rate limits](rate-limits.md). Add delays between requests if needed.

## See Also

- [Rate Limits](rate-limits.md) - API rate limiting information
- [API Reference](../api/api-reference.md) - Endpoint documentation
- [Webhooks](webhooks.md) - Allocation notifications
