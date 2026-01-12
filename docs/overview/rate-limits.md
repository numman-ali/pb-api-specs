# Rate Limits

Source: https://docs.primarybid.fr/docs/overview/rate-limits

---

To ensure high levels of service for all users of the PrimaryBid Connect API, we apply usage limits to our APIs.

## Rate Limit Policy

Unless otherwise stated, limits are applied at the **IP address level**. We may occasionally adjust limits to prevent system abuse, and in this case, we will notify you in advance.

## Purpose of Rate Limiting

Concurrent rate limits restrict the maximum number of simultaneous requests-per-second (RPS) you can make to our APIs. The purpose is fourfold:

1. **Prevent Overuse** - Combat overuse that could render the API unavailable for all end users
2. **Security Protection** - Help protect against slow performance and malicious bot attacks such as:
   - Brute-force (BF) attacks
   - Denial-of-service (DoS/DDoS) attacks
   - Web scraping
3. **Reliability** - Provide our Partners with seamless reliability and scalability
4. **User Experience** - Deliver the best possible API experience by ensuring the safety of both the API and its users

## Current Limits

> **INFO**
>
> We have enforced a limit of **150 RPS** (requests per second) across all endpoints.

## Rate Limit Exceeded

When this limit is exceeded, API requests will be rejected with an HTTP response:

| HTTP Status | Code | Description |
|-------------|------|-------------|
| 429 | Too Many Requests | Rate limit exceeded |

### Example Error Response

```json
{
  "status": 429,
  "message": "Too many requests. Please try again later."
}
```

## Handling Rate Limits

### Best Practices

1. **Implement Exponential Backoff** - When you receive a 429 response, wait before retrying with increasing delays
2. **Cache Responses** - Cache API responses where appropriate to reduce the number of requests
3. **Use Pagination** - Retrieve data in smaller batches using pagination parameters
4. **Monitor Usage** - Track your API usage to stay within limits

### Example Retry Logic

```python
import time
import requests

def make_request_with_retry(url, headers, max_retries=3):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)

        if response.status_code == 429:
            wait_time = (2 ** attempt) * 1  # Exponential backoff
            time.sleep(wait_time)
            continue

        return response

    raise Exception("Max retries exceeded")
```

## Requesting Higher Limits

Should you require a higher rate limit of API usage, please reach out to a Solutions Engineer.

## See Also

- [Error Handling](http-error-codes.md) - HTTP error codes reference
- [Pagination](pagination.md) - Reduce requests with pagination
- [Authentication](authentication.md) - API authentication
