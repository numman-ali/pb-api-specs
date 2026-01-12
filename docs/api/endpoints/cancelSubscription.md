# Cancel Subscription

**Tag:** Subscriptions

**Endpoint ID:** cancelSubscription

---

Cancel a subscription

Cancels a subscription by its identifier.

AUTHORIZATIONS:
primary-bid-api-secretprimary-bid-api-subscriptionbasic
PATH PARAMETERS
subscriptionId
required
	
string

The identifier of the subscription to cancel

Responses
204
400
RESPONSE SCHEMA: application/json
status
required
	
number

errors
required
	
Array of objects (ValidationErrorModel)

message
required
	
string
PUT
/subscription/{subscriptionId}/cancel
Response samples
400
Content type
application/json
Copy
Expand allCollapse all
{
"status": 400,
"errors": 
[
{}
],
"message": "Bad Request"
}

Healthcheck

