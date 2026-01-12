# PrimaryBid Commercial API

Source: https://docs.primarybid.fr/api

---

Skip to main content
PrimaryBid
Documentation
API
PrimaryBid
Offers
Subscriptions
Healthcheck
API docs by Redocly
PrimaryBid Commercial API (2.0)

Download OpenAPI specification:Download

PrimaryBid Commercial Integrations API

Offers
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
Get all subscriptions

Retrieves all accessible PrimaryBid subscriptions.

AUTHORIZATIONS:
primary-bid-api-secretprimary-bid-api-subscriptionbasic
QUERY PARAMETERS
offerId	
string
Example: offerId=8ecd493a-562f-45b3-b1a5-4d05d3eb5f2c

When specified, only returns subscriptions placed on a specific offer id.


offset	
number
Example: offset=0

When specified, determines the starting point from which the API should begin returning subscriptions. It is used in conjunction with the field limit to implement pagination. By specifying an offset value, you can retrieve different sets of subscriptions in subsequent API calls. For example, if you set the field offset to 20 and the field limit to 10, the API will return subscriptions starting from the 21st up to the 30th item.


limit	
number
Example: limit=10

When specified, it refers to the maximum number of subscriptions that should be returned in a single API response.

For example, if you set the field limit to 10, the API will return a maximum of 10 subscriptions in the response.

Together with the field offset allows retrieving a smaller subset of subscriptions, enabling pagination. By adjusting both the offset and limit values, you can navigate through the complete list of subscriptions in smaller, manageable portions.

Responses
200
RESPONSE SCHEMA: application/json
Array 
id
required
	
string

A unique id generated by PrimaryBid for this subscription.


offerId
required
	
string

Reference to Offer (returned from GET /offer)


amountRequested
required
	
number

The cash amount of the subscription requested by the investor in the currency associated with the PrimaryBid API client. This amount should contain no more than 6 decimal places.


clientSubscriptionReference	
string

A reference given to PrimaryBid by the API client so that they can tie the subscription back to their records. A unique subscriptionId is additionally generated by PrimaryBid.


currency
required
	
string
Enum: "GBX" "GBP" "EUR" "USD" "NOK" "SEK" "DKK"

The currency of the cash amount of the subscription requested by the investor as per the currency associated with the PrimaryBid API client.


investorReferenceType	
string
Enum: "nino" "lei" "identity_card_number" "passport_number" "concat" "ssn" "other"

Describes the form of the investor reference. nino (National Insurance Number), lei (Legal Entity Identifier), identity_card_number (identification card number), passport_number (passport number), concat (MiFID II investor identifier)


investorReference	
string

Investor reference as per investorReferenceType


subscriptionType
required
	
string
Enum: "xo_qualified" "xo_unqualified" "discretionary_qualified" "discretionary_unqualified" "institutional"

Describes the type of investment based on the profile of the investor: xo_qualified (Execution-only, qualified investor), xo_unqualified (Execution-only, unqualified investor), discretionary_qualified (Discretionary investment, qualified investor), discretionary_unqualified (Discretionary investment, unqualified investor), institutional (Institutional investor)


status
required
	
string
Enum: "accepted" "rejected" "cancelled"

Information regarding a logged subscription. Status can be either accepted, rejected, or cancelled.


clientSubscriptionTimestamp
required
	
string <date-time>

The timestamp when the order is received by the API client's client.

Use the ISO 8601 format “1994-11-05T13:15:30Z”, where:

● “T” separates the day (YYYY-MM-DD) from the time (HH:MM:SS).

● ”Z” stands for the UTC standard.


isExistingShareholder	
boolean

Is the investor an existing shareholder?


numExistingShares	
number

Number of shares investor currently holds


isIssuerEmployee	
boolean

Is the investor an employee of the issuer?


membershipCode	
string

The access code for community offerings. Investors should have received it from the issuer.


membershipStatus	
string
Enum: "verified" "pending_checks" "code_not_found"

When a subscription to a community offering is accepted, PrimaryBid validates the membership code and returns its status which can be either verified or unverified.


subscriptionCategory	
string
Enum: "retail" "professional" "ecp/institutional"

The type of investment based on the profile of the investor:

● Retail - demand is coming from a private, unqualified investor;

● Professional - demand is coming from a certified investor;

● Institutional - demand is coming from a corporate investor.


accountType	
string
Enum: "general_investment" "tax_efficient"

The financial account category used to fund this subscription. Can be either a general investment account or a tax-efficient account.


residencyOfInvestors	
string
Enum: "AF" "AX" "AL" "DZ" "AS" "AD" "AO" "AI" "AQ" "AG" "AR" "AM" "AW" "AU" "AT" "AZ" "BS" "BH" "BD" "BB" "BY" "BE" "BZ" "BJ" "BM" "BT" "BO" "BQ" "BA" "BW" "BV" "BR" "IO" "BN" "BG" "BF" "BI" "KH" "CM" "CA" "CV" "KY" "CF" "TD" "CL" "CN" "CX" "CC" "CO" "KM" "CG" "CD" "CK" "CR" "CI" "HR" "CU" "CW" "CY" "CZ" "DK" "DJ" "DM" "DO" "EC" "EG" "SV" "GQ" "ER" "EE" "ET" "FK" "FO" "FJ" "FI" "FR" "GF" "PF" "TF" "GA" "GM" "GE" "DE" "GH" "GI" "GR" "GL" "GD" "GP" "GU" "GT" "GG" "GN" "GW" "GY" "HT" "HM" "VA" "HN" "HK" "HU" "IS" "IN" "ID" "IR" "IQ" "IE" "IM" "IL" "IT" "JM" "JP" "JE" "JO" "KZ" "KE" "KI" "KR" "KP" "KW" "KG" "LA" "LV" "LB" "LS" "LR" "LY" "LI" "LT" "LU" "MO" "MK" "MG" "MW" "MY" "MV" "ML" "MT" "MH" "MQ" "MR" "MU" "YT" "MX" "FM" "MD" "MC" "MN" "ME" "MS" "MA" "MZ" "MM" "NA" "NR" "NP" "NL" "NC" "NZ" "NI" "NE" "NG" "NU" "NF" "MP" "NO" "OM" "PK" "PW" "PS" "PA" "PG" "PY" "PE" "PH" "PN" "PL" "PT" "PR" "QA" "RE" "RO" "RU" "RW" "BL" "SH" "KN" "LC" "MF" "PM" "VC" "WS" "SM" "ST" "SA" "SN" "RS" "SC" "SL" "SG" "SX" "SK" "SI" "SB" "SO" "ZA" "GS" "SS" "ES" "LK" "SD" "SR" "SJ" "SZ" "SE" "CH" "SY" "TW" "TJ" "TZ" "TH" "TL" "TG" "TK" "TO" "TT" "TN" "TR" "TM" "TC" "TV" "UG" "UA" "AE" "GB" "US" "UM" "UY" "UZ" "VU" "VE" "VN" "VG" "VI" "WF" "EH" "YE" "ZM" "ZW"

The residency of the investors as a country code

GET
/subscription
Response samples
200
Content type
application/json
Copy
Expand allCollapse all
[
{
"id": "string",
"offerId": "string",
"amountRequested": 0,
"clientSubscriptionReference": "string",
"currency": "GBX",
"investorReferenceType": "nino",
"investorReference": "string",
"subscriptionType": "xo_qualified",
"status": "accepted",
"clientSubscriptionTimestamp": "2019-08-24T14:15:22Z",
"isExistingShareholder": true,
"numExistingShares": 0,
"isIssuerEmployee": true,
"membershipCode": "string",
"membershipStatus": "verified",
"subscriptionCategory": "retail",
"accountType": "general_investment",
"residencyOfInvestors": "AF"
}
]
Create a new subscription

Creates a new subscription.

Note: Calling the POST/subscription endpoint several times, with identical request bodies, creates multiple records. To prevent data duplication, we suggest setting up some rules at your end.

AUTHORIZATIONS:
primary-bid-api-secretprimary-bid-api-subscriptionbasic
REQUEST BODY SCHEMA: application/json
required
offerId
required
	
string

Reference to Offer (returned from GET /offer)


amountRequested
required
	
number

The cash amount of the subscription requested by the investor in the currency associated with the PrimaryBid API client. This amount should contain no more than 6 decimal places.


subscriptionType
required
	
string
Deprecated
Enum: "xo_qualified" "xo_unqualified" "discretionary_qualified" "discretionary_unqualified" "institutional"

Describes the type of investment based on the profile of the investor: xo_qualified (Execution-only, qualified investor), xo_unqualified (Execution-only, unqualified investor), discretionary_qualified (Discretionary investment, qualified investor), discretionary_unqualified (Discretionary investment, unqualified investor), institutional (Institutional investor). If neither subscription type or subscription category are provided, then value will default to 'discretionary_qualified'.


subscriptionCategory
required
	
string
Enum: "retail" "professional" "ecp/institutional"

Describes the type of investment based on the profile of the investor: retail (Execution-only), professional (Professional investment), Institutional (Institutional investor). If neither subscription type or subscription category are provided, then value will default to 'professional'.


clientSubscriptionTimestamp
required
	
string <date-time>

The timestamp when the order is received by the API client's client.

Use the ISO 8601 format “1994-11-05T13:15:30Z”, where:

● “T” separates the day (YYYY-MM-DD) from the time (HH:MM:SS).

● ”Z” stands for the UTC standard.


clientSubscriptionReference	
string

A reference given to PrimaryBid by the API client so that they can tie the subscription back to their records. A unique subscriptionId is additionally generated by PrimaryBid.


investorReferenceType	
string
Enum: "nino" "lei" "identity_card_number" "passport_number" "concat" "ssn" "other"

Describes the form of the investor reference. nino (National Insurance Number), lei (Legal Entity Identifier), identity_card_number (identification card number), passport_number (passport number), concat (MiFID II investor identifier)


investorReference	
string

Investor reference as per investorReferenceType


isExistingShareholder	
boolean

Is the investor an existing shareholder?


numExistingShares	
number

How many existing shares does the shareholder own?


isIssuerEmployee	
boolean

Is the investor an employee of the issuer?


currency
required
	
string
Enum: "GBX" "GBP" "EUR" "USD" "NOK" "SEK" "DKK"

The currency of the cash amount of the subscription requested by the investor as per the currency associated with the PrimaryBid API client.


membershipCode	
string

The access code for community offerings. Investors should have received it from the issuer.


accountType
required
	
string
Enum: "general_investment" "tax_efficient"

The financial account category used to fund this subscription. Can be either a general investment account or a tax-efficient account.


residencyOfInvestors	
string
Enum: "AF" "AX" "AL" "DZ" "AS" "AD" "AO" "AI" "AQ" "AG" "AR" "AM" "AW" "AU" "AT" "AZ" "BS" "BH" "BD" "BB" "BY" "BE" "BZ" "BJ" "BM" "BT" "BO" "BQ" "BA" "BW" "BV" "BR" "IO" "BN" "BG" "BF" "BI" "KH" "CM" "CA" "CV" "KY" "CF" "TD" "CL" "CN" "CX" "CC" "CO" "KM" "CG" "CD" "CK" "CR" "CI" "HR" "CU" "CW" "CY" "CZ" "DK" "DJ" "DM" "DO" "EC" "EG" "SV" "GQ" "ER" "EE" "ET" "FK" "FO" "FJ" "FI" "FR" "GF" "PF" "TF" "GA" "GM" "GE" "DE" "GH" "GI" "GR" "GL" "GD" "GP" "GU" "GT" "GG" "GN" "GW" "GY" "HT" "HM" "VA" "HN" "HK" "HU" "IS" "IN" "ID" "IR" "IQ" "IE" "IM" "IL" "IT" "JM" "JP" "JE" "JO" "KZ" "KE" "KI" "KR" "KP" "KW" "KG" "LA" "LV" "LB" "LS" "LR" "LY" "LI" "LT" "LU" "MO" "MK" "MG" "MW" "MY" "MV" "ML" "MT" "MH" "MQ" "MR" "MU" "YT" "MX" "FM" "MD" "MC" "MN" "ME" "MS" "MA" "MZ" "MM" "NA" "NR" "NP" "NL" "NC" "NZ" "NI" "NE" "NG" "NU" "NF" "MP" "NO" "OM" "PK" "PW" "PS" "PA" "PG" "PY" "PE" "PH" "PN" "PL" "PT" "PR" "QA" "RE" "RO" "RU" "RW" "BL" "SH" "KN" "LC" "MF" "PM" "VC" "WS" "SM" "ST" "SA" "SN" "RS" "SC" "SL" "SG" "SX" "SK" "SI" "SB" "SO" "ZA" "GS" "SS" "ES" "LK" "SD" "SR" "SJ" "SZ" "SE" "CH" "SY" "TW" "TJ" "TZ" "TH" "TL" "TG" "TK" "TO" "TT" "TN" "TR" "TM" "TC" "TV" "UG" "UA" "AE" "GB" "US" "UM" "UY" "UZ" "VU" "VE" "VN" "VG" "VI" "WF" "EH" "YE" "ZM" "ZW"

The residency of the investors as a country code

Responses
201
RESPONSE SCHEMA: application/json
id
required
	
string

A unique id generated by PrimaryBid for this subscription.


offerId
required
	
string

Reference to Offer (returned from GET /offer)


amountRequested
required
	
number

The cash amount of the subscription requested by the investor in the currency associated with the PrimaryBid API client. This amount should contain no more than 6 decimal places.


clientSubscriptionReference	
string

A reference given to PrimaryBid by the API client so that they can tie the subscription back to their records. A unique subscriptionId is additionally generated by PrimaryBid.


currency
required
	
string
Enum: "GBX" "GBP" "EUR" "USD" "NOK" "SEK" "DKK"

The currency of the cash amount of the subscription requested by the investor as per the currency associated with the PrimaryBid API client.


investorReferenceType	
string
Enum: "nino" "lei" "identity_card_number" "passport_number" "concat" "ssn" "other"

Describes the form of the investor reference. nino (National Insurance Number), lei (Legal Entity Identifier), identity_card_number (identification card number), passport_number (passport number), concat (MiFID II investor identifier)


investorReference	
string

Investor reference as per investorReferenceType


subscriptionType
required
	
string
Enum: "xo_qualified" "xo_unqualified" "discretionary_qualified" "discretionary_unqualified" "institutional"

Describes the type of investment based on the profile of the investor: xo_qualified (Execution-only, qualified investor), xo_unqualified (Execution-only, unqualified investor), discretionary_qualified (Discretionary investment, qualified investor), discretionary_unqualified (Discretionary investment, unqualified investor), institutional (Institutional investor)


status
required
	
string
Enum: "accepted" "rejected" "cancelled"

Information regarding a logged subscription. Status can be either accepted, rejected, or cancelled.


clientSubscriptionTimestamp
required
	
string <date-time>

The timestamp when the order is received by the API client's client.

Use the ISO 8601 format “1994-11-05T13:15:30Z”, where:

● “T” separates the day (YYYY-MM-DD) from the time (HH:MM:SS).

● ”Z” stands for the UTC standard.


isExistingShareholder	
boolean

Is the investor an existing shareholder?


numExistingShares	
number

Number of shares investor currently holds


isIssuerEmployee	
boolean

Is the investor an employee of the issuer?


membershipCode	
string

The access code for community offerings. Investors should have received it from the issuer.


membershipStatus	
string
Enum: "verified" "pending_checks" "code_not_found"

When a subscription to a community offering is accepted, PrimaryBid validates the membership code and returns its status which can be either verified or unverified.


subscriptionCategory	
string
Enum: "retail" "professional" "ecp/institutional"

The type of investment based on the profile of the investor:

● Retail - demand is coming from a private, unqualified investor;

● Professional - demand is coming from a certified investor;

● Institutional - demand is coming from a corporate investor.


accountType	
string
Enum: "general_investment" "tax_efficient"

The financial account category used to fund this subscription. Can be either a general investment account or a tax-efficient account.


residencyOfInvestors	
string
Enum: "AF" "AX" "AL" "DZ" "AS" "AD" "AO" "AI" "AQ" "AG" "AR" "AM" "AW" "AU" "AT" "AZ" "BS" "BH" "BD" "BB" "BY" "BE" "BZ" "BJ" "BM" "BT" "BO" "BQ" "BA" "BW" "BV" "BR" "IO" "BN" "BG" "BF" "BI" "KH" "CM" "CA" "CV" "KY" "CF" "TD" "CL" "CN" "CX" "CC" "CO" "KM" "CG" "CD" "CK" "CR" "CI" "HR" "CU" "CW" "CY" "CZ" "DK" "DJ" "DM" "DO" "EC" "EG" "SV" "GQ" "ER" "EE" "ET" "FK" "FO" "FJ" "FI" "FR" "GF" "PF" "TF" "GA" "GM" "GE" "DE" "GH" "GI" "GR" "GL" "GD" "GP" "GU" "GT" "GG" "GN" "GW" "GY" "HT" "HM" "VA" "HN" "HK" "HU" "IS" "IN" "ID" "IR" "IQ" "IE" "IM" "IL" "IT" "JM" "JP" "JE" "JO" "KZ" "KE" "KI" "KR" "KP" "KW" "KG" "LA" "LV" "LB" "LS" "LR" "LY" "LI" "LT" "LU" "MO" "MK" "MG" "MW" "MY" "MV" "ML" "MT" "MH" "MQ" "MR" "MU" "YT" "MX" "FM" "MD" "MC" "MN" "ME" "MS" "MA" "MZ" "MM" "NA" "NR" "NP" "NL" "NC" "NZ" "NI" "NE" "NG" "NU" "NF" "MP" "NO" "OM" "PK" "PW" "PS" "PA" "PG" "PY" "PE" "PH" "PN" "PL" "PT" "PR" "QA" "RE" "RO" "RU" "RW" "BL" "SH" "KN" "LC" "MF" "PM" "VC" "WS" "SM" "ST" "SA" "SN" "RS" "SC" "SL" "SG" "SX" "SK" "SI" "SB" "SO" "ZA" "GS" "SS" "ES" "LK" "SD" "SR" "SJ" "SZ" "SE" "CH" "SY" "TW" "TJ" "TZ" "TH" "TL" "TG" "TK" "TO" "TT" "TN" "TR" "TM" "TC" "TV" "UG" "UA" "AE" "GB" "US" "UM" "UY" "UZ" "VU" "VE" "VN" "VG" "VI" "WF" "EH" "YE" "ZM" "ZW"

The residency of the investors as a country code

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
POST
/subscription
Request samples
Payload
Content type
application/json
Copy
{
"offerId": "string",
"amountRequested": 0,
"subscriptionType": "xo_qualified",
"subscriptionCategory": "retail",
"clientSubscriptionTimestamp": "2019-08-24T14:15:22Z",
"clientSubscriptionReference": "string",
"investorReferenceType": "nino",
"investorReference": "string",
"isExistingShareholder": true,
"numExistingShares": 0,
"isIssuerEmployee": true,
"currency": "GBP",
"membershipCode": "string",
"accountType": "general_investment",
"residencyOfInvestors": "AF"
}
Response samples
201400
Content type
application/json
Copy
{
"id": "string",
"offerId": "string",
"amountRequested": 0,
"clientSubscriptionReference": "string",
"currency": "GBX",
"investorReferenceType": "nino",
"investorReference": "string",
"subscriptionType": "xo_qualified",
"status": "accepted",
"clientSubscriptionTimestamp": "2019-08-24T14:15:22Z",
"isExistingShareholder": true,
"numExistingShares": 0,
"isIssuerEmployee": true,
"membershipCode": "string",
"membershipStatus": "verified",
"subscriptionCategory": "retail",
"accountType": "general_investment",
"residencyOfInvestors": "AF"
}
Get specific subscription

Gets a subscription by its identifier.

AUTHORIZATIONS:
primary-bid-api-secretprimary-bid-api-subscriptionbasic
PATH PARAMETERS
subscriptionId
required
	
string
Responses
200
RESPONSE SCHEMA: application/json
id
required
	
string

A unique id generated by PrimaryBid for this subscription.


offerId
required
	
string

Reference to Offer (returned from GET /offer)


amountRequested
required
	
number

The cash amount of the subscription requested by the investor in the currency associated with the PrimaryBid API client. This amount should contain no more than 6 decimal places.


clientSubscriptionReference	
string

A reference given to PrimaryBid by the API client so that they can tie the subscription back to their records. A unique subscriptionId is additionally generated by PrimaryBid.


currency
required
	
string
Enum: "GBX" "GBP" "EUR" "USD" "NOK" "SEK" "DKK"

The currency of the cash amount of the subscription requested by the investor as per the currency associated with the PrimaryBid API client.


investorReferenceType	
string
Enum: "nino" "lei" "identity_card_number" "passport_number" "concat" "ssn" "other"

Describes the form of the investor reference. nino (National Insurance Number), lei (Legal Entity Identifier), identity_card_number (identification card number), passport_number (passport number), concat (MiFID II investor identifier)


investorReference	
string

Investor reference as per investorReferenceType


subscriptionType
required
	
string
Enum: "xo_qualified" "xo_unqualified" "discretionary_qualified" "discretionary_unqualified" "institutional"

Describes the type of investment based on the profile of the investor: xo_qualified (Execution-only, qualified investor), xo_unqualified (Execution-only, unqualified investor), discretionary_qualified (Discretionary investment, qualified investor), discretionary_unqualified (Discretionary investment, unqualified investor), institutional (Institutional investor)


status
required
	
string
Enum: "accepted" "rejected" "cancelled"

Information regarding a logged subscription. Status can be either accepted, rejected, or cancelled.


clientSubscriptionTimestamp
required
	
string <date-time>

The timestamp when the order is received by the API client's client.

Use the ISO 8601 format “1994-11-05T13:15:30Z”, where:

● “T” separates the day (YYYY-MM-DD) from the time (HH:MM:SS).

● ”Z” stands for the UTC standard.


isExistingShareholder	
boolean

Is the investor an existing shareholder?


numExistingShares	
number

Number of shares investor currently holds


isIssuerEmployee	
boolean

Is the investor an employee of the issuer?


membershipCode	
string

The access code for community offerings. Investors should have received it from the issuer.


membershipStatus	
string
Enum: "verified" "pending_checks" "code_not_found"

When a subscription to a community offering is accepted, PrimaryBid validates the membership code and returns its status which can be either verified or unverified.


subscriptionCategory	
string
Enum: "retail" "professional" "ecp/institutional"

The type of investment based on the profile of the investor:

● Retail - demand is coming from a private, unqualified investor;

● Professional - demand is coming from a certified investor;

● Institutional - demand is coming from a corporate investor.


accountType	
string
Enum: "general_investment" "tax_efficient"

The financial account category used to fund this subscription. Can be either a general investment account or a tax-efficient account.


residencyOfInvestors	
string
Enum: "AF" "AX" "AL" "DZ" "AS" "AD" "AO" "AI" "AQ" "AG" "AR" "AM" "AW" "AU" "AT" "AZ" "BS" "BH" "BD" "BB" "BY" "BE" "BZ" "BJ" "BM" "BT" "BO" "BQ" "BA" "BW" "BV" "BR" "IO" "BN" "BG" "BF" "BI" "KH" "CM" "CA" "CV" "KY" "CF" "TD" "CL" "CN" "CX" "CC" "CO" "KM" "CG" "CD" "CK" "CR" "CI" "HR" "CU" "CW" "CY" "CZ" "DK" "DJ" "DM" "DO" "EC" "EG" "SV" "GQ" "ER" "EE" "ET" "FK" "FO" "FJ" "FI" "FR" "GF" "PF" "TF" "GA" "GM" "GE" "DE" "GH" "GI" "GR" "GL" "GD" "GP" "GU" "GT" "GG" "GN" "GW" "GY" "HT" "HM" "VA" "HN" "HK" "HU" "IS" "IN" "ID" "IR" "IQ" "IE" "IM" "IL" "IT" "JM" "JP" "JE" "JO" "KZ" "KE" "KI" "KR" "KP" "KW" "KG" "LA" "LV" "LB" "LS" "LR" "LY" "LI" "LT" "LU" "MO" "MK" "MG" "MW" "MY" "MV" "ML" "MT" "MH" "MQ" "MR" "MU" "YT" "MX" "FM" "MD" "MC" "MN" "ME" "MS" "MA" "MZ" "MM" "NA" "NR" "NP" "NL" "NC" "NZ" "NI" "NE" "NG" "NU" "NF" "MP" "NO" "OM" "PK" "PW" "PS" "PA" "PG" "PY" "PE" "PH" "PN" "PL" "PT" "PR" "QA" "RE" "RO" "RU" "RW" "BL" "SH" "KN" "LC" "MF" "PM" "VC" "WS" "SM" "ST" "SA" "SN" "RS" "SC" "SL" "SG" "SX" "SK" "SI" "SB" "SO" "ZA" "GS" "SS" "ES" "LK" "SD" "SR" "SJ" "SZ" "SE" "CH" "SY" "TW" "TJ" "TZ" "TH" "TL" "TG" "TK" "TO" "TT" "TN" "TR" "TM" "TC" "TV" "UG" "UA" "AE" "GB" "US" "UM" "UY" "UZ" "VU" "VE" "VN" "VG" "VI" "WF" "EH" "YE" "ZM" "ZW"

The residency of the investors as a country code

GET
/subscription/{subscriptionId}
Response samples
200
Content type
application/json
Copy
{
"id": "string",
"offerId": "string",
"amountRequested": 0,
"clientSubscriptionReference": "string",
"currency": "GBX",
"investorReferenceType": "nino",
"investorReference": "string",
"subscriptionType": "xo_qualified",
"status": "accepted",
"clientSubscriptionTimestamp": "2019-08-24T14:15:22Z",
"isExistingShareholder": true,
"numExistingShares": 0,
"isIssuerEmployee": true,
"membershipCode": "string",
"membershipStatus": "verified",
"subscriptionCategory": "retail",
"accountType": "general_investment",
"residencyOfInvestors": "AF"
}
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
Get healthcheck status

Retrieve status and availability of the API

Responses
200 

The Health Check is successful

RESPONSE SCHEMA: application/json
status	
string

info	
object or null

error	
object or null

details	
object
503 

The Health Check is not successful

RESPONSE SCHEMA: application/json
status	
string

info	
object or null

error	
object or null

details	
object
GET
/healthcheck
Response samples
200503
Content type
application/json
Copy
Expand allCollapse all
{
"status": "ok",
"info": 
{
"database": 
{}
},
"error": { },
"details": 
{
"database": 
{}
}
}