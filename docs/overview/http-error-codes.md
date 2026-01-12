# Error Handling

Source: https://docs.primarybid.fr/docs/overview/http-error-codes

---

## Endpoint Error Response

In the case of non-2xx HTTP status responses, endpoints return details of errors using the following schema:

```json
{
  "status": 400,
  "errors": [
    {
      "property": "fieldName",
      "messages": [
        "error message 1",
        "error message 2"
      ]
    }
  ],
  "message": "Human-readable error description"
}
```

> **NOTE**
>
> The `errors` array is relevant to POST endpoints which receive JSON in the request body.

### Example Error Response

An example HTTP 400 response for a subscription with validation errors:

```json
{
  "status": 400,
  "errors": [
    {
      "property": "amountRequested",
      "messages": [
        "key missing from body",
        "must be greater than zero",
        "value must be a number"
      ]
    },
    {
      "property": "investorReferenceType",
      "messages": [
        "must be one of nino, lei, concat"
      ]
    }
  ],
  "message": "Bad Request"
}
```

## HTTP Response Codes

An overview of response codes that the PrimaryBid Connect API can return following a request:

### Success Codes (2xx)

| Code | Name | Description |
|------|------|-------------|
| 200 | OK | The request has succeeded |
| 201 | Created | The request has succeeded and a new resource has been created |
| 204 | No Content | Response to a successful operation that does not return a body (e.g., DELETE or cancel operations) |

### Client Error Codes (4xx)

| Code | Name | Description |
|------|------|-------------|
| 400 | Bad Request | The request was unacceptable, often due to a missing required parameter/field, or an incorrect type |
| 401 | Unauthorized | No valid API key/secret was supplied (authentication failure) |
| 403 | Forbidden | The request is valid, but the server is refusing to respond (authorization failure) |
| 404 | Not Found | The server can't find the requested resource |
| 405 | Method Not Allowed | Invalid HTTP method on the requested resource |
| 409 | Conflict | The request could not be processed due to a conflict in the current state of the resource (e.g., edit conflict between multiple simultaneous updates) |
| 422 | Unprocessable Entity | The parameters had the correct type but one or more were not valid |
| 429 | Too Many Requests | Rate limit exceeded. See [Rate Limits](rate-limits.md) |

### Server Error Codes (5xx)

| Code | Name | Description |
|------|------|-------------|
| 500 | Internal Server Error | An unexpected error occurred on the server |
| 502 | Bad Gateway | The server received an invalid response from an upstream server |
| 503 | Service Unavailable | The server is temporarily unavailable (maintenance or overload) |
| 504 | Gateway Timeout | The upstream server did not respond in time |

## Error Handling Best Practices

### 1. Always Check Status Codes

```python
response = requests.post(url, json=data, headers=headers)

if response.status_code == 201:
    # Success - subscription created
    subscription = response.json()
elif response.status_code == 400:
    # Validation error - check errors array
    errors = response.json().get('errors', [])
    for error in errors:
        print(f"{error['property']}: {error['messages']}")
elif response.status_code == 401:
    # Authentication failed
    print("Check your API credentials")
elif response.status_code == 429:
    # Rate limited - implement backoff
    time.sleep(1)
```

### 2. Parse Error Details

For 400 responses, iterate through the `errors` array to identify which fields have issues:

```javascript
if (response.status === 400) {
  const { errors } = await response.json();

  errors.forEach(error => {
    console.log(`Field: ${error.property}`);
    error.messages.forEach(msg => console.log(`  - ${msg}`));
  });
}
```

### 3. Implement Retry Logic

For transient errors (429, 5xx), implement exponential backoff:

```python
def make_request_with_retry(url, headers, data, max_retries=3):
    for attempt in range(max_retries):
        response = requests.post(url, json=data, headers=headers)

        if response.status_code in [429, 500, 502, 503, 504]:
            wait_time = (2 ** attempt)
            time.sleep(wait_time)
            continue

        return response

    raise Exception("Max retries exceeded")
```

## See Also

- [Rate Limits](rate-limits.md) - API rate limiting information
- [Authentication](authentication.md) - Authentication troubleshooting
- [API Reference](../api/api-reference.md) - Complete endpoint documentation
