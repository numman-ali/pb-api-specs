# Data Flow

Source: https://docs.primarybid.fr/docs/overview/data-flow-overview

---

![Data Flow Diagram](../../assets/data-flow-diagram-ee715e6d7d699623677638cb83a9fa75.png)

## Overview

PrimaryBid Connect API facilitates bi-directional communication between PrimaryBid's services and external API client(s).

- PrimaryBid sends API clients notifications via client-configured webhooks
- Clients can request/send information to PrimaryBid via a RESTful web API interface

## Communication Protocol

All communication is via HTTPS protocol. You can learn more about our authentication protocols via [Authentication](authentication.md).

All data is encrypted at rest and in transit.

## Base URLs

PrimaryBid Connect API supports connections across our Staging and Production environments.

The following base URLs will be made available subject to the regional jurisdiction of the Partner:

- **Staging UK:** https://stagingapi.primarybid.com
- **Production UK:** https://api.primarybid.com
- **Staging FR:** https://stagingapi.primarybid.fr
- **Production FR:** https://api.primarybid.fr

## Example Integration Flow

In a typical use case, a PrimaryBid Connect API integration will include the following:

- PrimaryBid triggered webhooks to notify API clients during key phases of an offer (for more information refer to [Webhooks](webhooks.md))
- Real-time API requests to submit subscriptions directed to our Subscriptions endpoint

## Basic Terms

### Offer

A public offering that involves the sale of equity shares or other financial instruments such as bonds to the public in order to raise capital. PrimaryBid provides access to the following offer types: IPOs, follow-ons, bonds, block, and SPACs, with investment trusts as a sub-category. Our API provides all the offer metadata needed to provide a customisable branded experience for Retail Investors on your platform.

### Subscription

The quantity and price at which a Retail Investor wishes to invest in an offer via the PrimaryBid Connect API. The subscription is considered pending until the Allocation phase of an offer has completed.

### Allocation

The final number of shares a Retail Investor has been allocated (commonly referred to as an Allotment). The quantity may be different to what was initially subscribed for, pending a scaledown depending on demand.

Following the completion of an offer, the settlement of shares typically occurs outside of the scope of the PrimaryBid Connect API.
