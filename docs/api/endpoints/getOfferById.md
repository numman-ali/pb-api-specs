# Get Offer By ID

**Tag:** Offers

**Endpoint ID:** getOfferById

---

Get an offer by its identifier
AUTHORIZATIONS:
primary-bid-api-secretprimary-bid-api-subscriptionbasic
PATH PARAMETERS
offerId
required
	
string

The identifier of the offer to be retrieved

Responses
200
RESPONSE SCHEMA: application/json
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
404 

No offer found matching identifier

GET
/offer/{offerId}
Response samples
200400
Content type
application/json
Copy
Expand allCollapse all
{
"id": "string",
"offerType": "ipo",
"offerSubType": "company_placing",
"details": 
{
"countryCode": "GB",
"estTargetRaise": 0,
"status": "open_for_subscription",
"type": "ipo",
"subType": "primary",
"pressReleaseLink": "string",
"landingPageLink": "https://backmarket.primarybid",
"membershipRequired": "Optional",
"offeringDocuments": 
{}
},
"textProperties": 
{
"legalDisclaimer": "string",
"specialInstruction": "string",
"restriction": "string",
"offerDiscount": "string",
"priceless": "string",
"useOfProceeds": "string",
"title": "string",
"companyAnnouncements": "string",
"keyInformation": "string"
},
"pricingAndOrderLimits": 
{
"priceType": "fixed",
"offerPrice": 0,
"minimumPrice": 0,
"maximumPrice": 0,
"discountFrom": 0,
"discountTo": 0,
"discount": 0,
"currency": "GBX",
"hardMaxLimit": 0,
"hardMinLimit": 0,
"acceptedCurrency": "GBP"
},
"dates": 
{
"offerStartDateTime": "2019-08-24T14:15:22Z",
"offerEndDateTime": "2019-08-24T14:15:22Z",
"offerEarlyClose": "2019-08-24T14:15:22Z",
"lastModifiedOn": "2019-08-24T14:15:22Z",
"admissionDateTime": "2019-08-24T14:15:22Z"
},
"issuer": 
{
"companyName": "string",
"businessDescriptionText": "string",
"sector": "string",
"ticker": "string",
"exchangeMic": "string",
"sellerName": "string",
"fttRequired": true,
"securityIdentifier": "string"
}
}

Subscriptions

