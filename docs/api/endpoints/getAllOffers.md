# Get All Offers

**Tag:** Offers

**Endpoint ID:** getAllOffers

---

Get all offers

Retrieves all accessible PrimaryBid offers.

AUTHORIZATIONS:
primary-bid-api-secretprimary-bid-api-subscriptionbasic
QUERY PARAMETERS
modifiedAfter	
string
Example: modifiedAfter=2020-09-01T12:00:00Z

When specified, only return Offers modified on or after this iso_datetime (aka ISO 8601 format “1994-11-05T13:15:30Z”), where:

“T” separates the day (YYYY-MM-DD) from the time (HH:MM:SS).
”Z” represents the Coordinated Universal Time (UTC).
Use of modifiedAfter URI query parameter is the recommended method to poll for the presence of new Offers.


offset	
number
Example: offset=0

When specified, it refers to the maximum number of offers that should be returned in a single API response.

For example, if you set the field limit to 10, the API will return a maximum of 10 offers in the response.

Together with the field offset allows retrieving a smaller subset of offers, enabling pagination. By adjusting both the offset and limit values, you can navigate through the complete list of offers in smaller, manageable portions.


limit	
number
Example: limit=10

When specified, determines the starting point from which the API should begin returning offers. It is used in conjunction with the field limit to implement pagination. By specifying an offset value, you can retrieve different sets of items in subsequent API calls.

For example, if you set the field offset to 20 and the field limit to 10, the API will return offers starting from the 21st up to the 30th item.

Responses
200
RESPONSE SCHEMA: application/json
Array 
id
required
	
string

offerType
required
	
string
Enum: "primary" "secondary" "ipo" "fixed_income"

The type of public offering used to raise funds.


offerSubType
required
	
string
Enum: "company_placing" "investment_trust" "blocks" "company_ipo" "investment_trust_ipo" "corporate_bond" "government_bond"

The subtype of the offer launched to raise capital.


details
required
	
object (OfferDetailModel)

textProperties
required
	
object (OfferTextModel)

pricingAndOrderLimits
required
	
object (OfferPricingAndOrderLimitsModel)

dates
required
	
object (OfferDatesModel)

issuer
required
	
object (OfferIssuerModel)
400
RESPONSE SCHEMA: application/json
error
required
	
string

message
required
	
string

validationErrors	
Array of strings
GET
/offer
Response samples
200400
Content type
application/json
Copy
Expand allCollapse all
[
{
"id": "string",
"offerType": "ipo",
"offerSubType": "company_placing",
"details": 
{},
"textProperties": 
{},
"pricingAndOrderLimits": 
{},
"dates": 
{},
"issuer": 
{}
}
]

