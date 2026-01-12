# PrimaryBid Developer Portal Documentation

## Complete Documentation Archive

This repository contains a comprehensive, systematically extracted archive of the PrimaryBid Developer Portal documentation. All content has been extracted, organized, and structured for easy navigation and reference.

**Source:** https://docs.primarybid.fr/
**Extraction Date:** 2026-01-12
**Total Pages:** 37 documentation pages + API reference

---

## Table of Contents

1. [Overview](#overview)
2. [Documentation Structure](#documentation-structure)
3. [Quick Navigation](#quick-navigation)
4. [API Reference](#api-reference)
5. [Getting Started](#getting-started)
6. [Contact Information](#contact-information)

---

## Overview

The PrimaryBid Connect API is a RESTful API containing a set of HTTPS-based resource-oriented URLs allowing PrimaryBid Partners to participate in PrimaryBid offers. This documentation covers:

- **Complete API Reference** - All endpoints, parameters, and response schemas
- **Integration Guides** - Authentication, webhooks, and onboarding processes
- **Technical Specifications** - Rate limits, error handling, pagination, and security
- **Glossary & FAQs** - Comprehensive terminology and frequently asked questions

### What You Can Do with PrimaryBid Connect API

**Offers Service**
- Retrieve details of all PrimaryBid offers
- Get specific offer information
- Receive notifications about deals

**Subscriptions Service**
- Retrieve all subscriptions
- Get specific subscription details
- Create new subscriptions for open offers
- Cancel existing subscriptions

**Allocations Service** *(Note: Currently extracted through API reference)*
- Retrieve all allocations for all PrimaryBid offers
- Get allocations for specific offers

---

## Documentation Structure

```
docs/
├── landing-page.md                    # Main portal landing page
├── overview/                          # Complete integration documentation
│   ├── introduction.md                # API overview and use cases
│   ├── data-flow-overview.md          # Data flow architecture
│   ├── onboarding.md                  # Onboarding process
│   ├── authentication.md              # Authentication methods
│   ├── getting-started-1.md           # Getting started guide
│   ├── webhooks.md                    # Webhook implementation
│   ├── rate-limits.md                 # Rate limiting policies
│   ├── idempotency.md                 # Idempotency guidelines
│   ├── request-and-response-format.md # Request/response formats
│   ├── http-error-codes.md            # Error handling
│   ├── pagination.md                  # Pagination implementation
│   ├── data-and-security.md           # Security practices
│   ├── connect-api-performance-and-scalability.md  # Performance guidelines
│   ├── glossary.md                    # Inline glossary
│   └── faqs.md                        # Frequently asked questions
├── api/                               # Complete API documentation
│   ├── api-reference.md               # Full API reference (29KB)
│   ├── api-page-screenshot.png        # Visual reference of API page
│   └── endpoints/                     # Individual endpoint documentation
│       ├── getAllOffers.md            # GET all offers
│       ├── getOfferById.md            # GET offer by ID
│       ├── getAllSubscriptions.md     # GET all subscriptions
│       ├── addSubscription.md         # POST create subscription
│       ├── getSubscriptionById.md     # GET subscription by ID
│       └── cancelSubscription.md      # DELETE subscription
└── glossary/                          # Terminology definitions
    ├── allocation.md
    ├── api.md
    ├── block.md
    ├── bond.md
    ├── follow_on.md
    ├── initial_public_offering.md
    ├── investment_trust.md
    ├── offer.md
    ├── rest.md
    ├── restful_web_api.md
    ├── spac.md
    ├── subscription.md
    ├── term_name.md
    └── webhook.md
```

---

## Quick Navigation

### Getting Started

Start your integration journey with these essential documents:

1. **[Introduction](docs/overview/introduction.md)** - Understand the API and its use cases
2. **[Data Flow Overview](docs/overview/data-flow-overview.md)** - Learn how data moves through the system
3. **[Authentication](docs/overview/authentication.md)** - Set up your API credentials
4. **[Getting Started Guide](docs/overview/getting-started-1.md)** - Step-by-step implementation
5. **[Onboarding Process](docs/overview/onboarding.md)** - Partner onboarding workflow

### Technical Implementation

Essential technical documentation for developers:

- **[Webhooks](docs/overview/webhooks.md)** - Implement real-time notifications
- **[Request & Response Formats](docs/overview/request-and-response-format.md)** - API data structures
- **[Error Handling](docs/overview/http-error-codes.md)** - HTTP status codes and error responses
- **[Pagination](docs/overview/pagination.md)** - Handle large datasets
- **[Idempotency](docs/overview/idempotency.md)** - Ensure safe retries
- **[Rate Limits](docs/overview/rate-limits.md)** - Understand API throttling

### Security & Performance

Critical information for production deployments:

- **[Data & Security](docs/overview/data-and-security.md)** - Security best practices
- **[Performance & Reliability](docs/overview/connect-api-performance-and-scalability.md)** - Scalability guidelines

### Reference Materials

- **[Complete API Reference](docs/api/api-reference.md)** - Full API specification (29KB)
- **[Glossary](docs/overview/glossary.md)** - Business and technical terminology
- **[FAQs](docs/overview/faqs.md)** - Common questions and answers

---

## API Reference

### Complete API Documentation

**[Full API Reference](docs/api/api-reference.md)** - Complete API specification with all endpoints, parameters, schemas, and examples (29,348 bytes)

**[API Page Screenshot](docs/api/api-page-screenshot.png)** - Visual reference of the complete API documentation page

### API Endpoints by Category

#### Offers

| Endpoint | Description | Documentation |
|----------|-------------|---------------|
| `GET /offers` | Retrieve all accessible PrimaryBid offers | [getAllOffers.md](docs/api/endpoints/getAllOffers.md) |
| `GET /offers/{id}` | Get a specific offer by its identifier | [getOfferById.md](docs/api/endpoints/getOfferById.md) |

#### Subscriptions

| Endpoint | Description | Documentation |
|----------|-------------|---------------|
| `GET /subscriptions` | Get all subscriptions | [getAllSubscriptions.md](docs/api/endpoints/getAllSubscriptions.md) |
| `POST /subscriptions` | Create a new subscription for an open offer | [addSubscription.md](docs/api/endpoints/addSubscription.md) |
| `GET /subscriptions/{id}` | Get specific subscription details | [getSubscriptionById.md](docs/api/endpoints/getSubscriptionById.md) |
| `PUT /subscriptions/{id}/cancel` | Cancel a subscription | [cancelSubscription.md](docs/api/endpoints/cancelSubscription.md) |

#### Health & Monitoring

| Endpoint | Description | Documentation |
|----------|-------------|---------------|
| `GET /healthcheck` | Get API health status | Included in full API reference |

### Authentication Methods

The API supports the following authentication methods:

1. **API Keys** - Credentials provided by PrimaryBid Solutions Engineer
2. **IP Whitelisting** - IP address/range restrictions
3. **Basic Authentication** - Standard HTTP basic auth

See [Authentication Documentation](docs/overview/authentication.md) for detailed implementation.

---

## Getting Started

### Prerequisites

Before integrating with PrimaryBid Connect API, you'll need:

1. **API Credentials** - Contact PrimaryBid Solutions Engineer
2. **IP Whitelist** - Provide your IP addresses/ranges to PrimaryBid
3. **Development Environment** - Set up your integration infrastructure

### Integration Steps

1. **Read the Documentation**
   - Start with [Introduction](docs/overview/introduction.md)
   - Review [Data Flow](docs/overview/data-flow-overview.md)
   - Understand [Authentication](docs/overview/authentication.md)

2. **Set Up Authentication**
   - Obtain API keys from PrimaryBid
   - Configure IP whitelist
   - Test connectivity

3. **Implement Core Features**
   - Follow [Getting Started Guide](docs/overview/getting-started-1.md)
   - Integrate [Webhooks](docs/overview/webhooks.md) for real-time updates
   - Implement error handling per [Error Handling Guide](docs/overview/http-error-codes.md)

4. **Test & Deploy**
   - Test all endpoints with sample data
   - Implement [Rate Limiting](docs/overview/rate-limits.md) handling
   - Review [Security Best Practices](docs/overview/data-and-security.md)
   - Deploy to production

### Quick Reference

**Base URLs:**
- Production: (Contact PrimaryBid for details)
- Sandbox/Test: (Contact PrimaryBid for details)

**API Version:** 2.0

**OpenAPI Specification:** Available at API documentation page (extraction attempted but redirected)

---

## Additional Resources

### Glossary

The [Glossary section](docs/glossary/) contains definitions for key terms:

- [Allocation](docs/glossary/allocation.md) - Share allocation after offer closes
- [Offer](docs/glossary/offer.md) - PrimaryBid investment opportunity
- [Subscription](docs/glossary/subscription.md) - Investor participation in an offer
- [Webhook](docs/glossary/webhook.md) - Real-time event notification
- [And 10 more terms...](docs/glossary/)

### Support Documentation

- **[FAQs](docs/overview/faqs.md)** - Frequently asked questions
- **[Glossary](docs/overview/glossary.md)** - Inline glossary in overview section

---

## Contact Information

**Ready to get started?**
Reach out to: partners@primarybid.com

**Official Website:**
https://www.primarybid.com/

**Developer Portal:**
https://docs.primarybid.fr/

**Contact Page:**
https://www.primarybid.com/uk/contact-us

---

## Documentation Notes

### Extraction Methodology

This documentation was systematically extracted using automated browser automation on 2026-01-12 from the official PrimaryBid Developer Portal. The extraction process ensured:

- **Complete Coverage** - All visible documentation pages captured
- **Structured Organization** - Logical folder hierarchy for easy navigation
- **Preserved Content** - Full text extraction with metadata
- **Visual References** - Screenshots of key pages for reference

### File Formats

- **Markdown (.md)** - All documentation in readable markdown format
- **PNG Images** - Screenshots for visual reference
- **Plain Text** - Easy to search, version control, and integrate

### Content Integrity

Each extracted document includes:
- Source URL for reference
- Page title
- Complete text content
- Extraction metadata

---

## License & Attribution

This documentation archive is derived from PrimaryBid's official Developer Portal for reference and integration purposes. All content is property of PrimaryBid.

**Original Source:** https://docs.primarybid.fr/
**Copyright:** PrimaryBid
**Purpose:** Integration reference and documentation archive

---

## Version History

- **v1.0.0** (2026-01-12) - Initial complete extraction
  - 15 overview documentation pages
  - 14 glossary term definitions
  - 1 complete API reference (29KB)
  - 6 individual endpoint documentation files
  - Landing page content
  - Visual screenshots

---

**Last Updated:** 2026-01-12
**Documentation Version:** Based on PrimaryBid Developer Portal as of 2026-01-12
**Total Files:** 37 markdown files + 2 PNG screenshots

---

For the most up-to-date information, always refer to the official PrimaryBid Developer Portal at https://docs.primarybid.fr/
