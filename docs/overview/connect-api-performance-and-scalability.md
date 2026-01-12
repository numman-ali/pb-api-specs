# Performance and Reliability

Source: https://docs.primarybid.fr/docs/overview/connect-api-performance-and-scalability

---

The PrimaryBid Connect API architecture is simple, secure, reliable, and designed with high availability in mind.

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Scalability** | The ability to support simultaneous requests without a negative impact on performance |
| **Performance** | The speed at which the API can process requests and interact with other services |

## Enterprise-Grade Scalability

A truly scalable API infrastructure supports significant volumes of traffic and exponential demand growth. To reduce complexity and provide faster response, PrimaryBid Connect API employs the best industry practices.

## Architecture Principles

### REST Architecture

Our API follows the **Representational State Transfer (REST)** software architectural style. REST allows separation between the server and the client, making data routing more simple, fast, flexible, and scalable.

| Benefit | Description |
|---------|-------------|
| **Simple Integration** | Much simpler to integrate than SOAP APIs |
| **Ubiquitous Standards** | Uses HTTP protocol and JSON |
| **Layered System** | Components are easier to upgrade |
| **Uniform Interface** | Familiar, easy-to-follow logic for developers |

### Stateless Interactions

Our API is stateless - it doesn't need data from previous sessions to fulfil requests. This provides:

- Each API call is treated independently
- The API can be deployed to multiple servers
- Many users can call the endpoints simultaneously

### API Gateways

Our architectural pattern uses gateways as a single entry point for all users that directs each request to the appropriate backend service.

| Advantage | Description |
|-----------|-------------|
| **Aggregation** | Reduces API requests by combining responses from multiple services |
| **Optimization** | Provides optimal API experience for each end user |
| **Security** | Serves as a barrier against API misuse |

### Cloud-Native Connectivity

We use an advanced autonomic system designed to solve problems of scalability, availability, and performance with high throughput. Features include:

- Fire-and-forget messaging pattern
- Built-in queue handling across replica sets
- Native clustering
- Simple, text-based protocol
- Architecture expansion without affecting running services

### Load Balancing

API calls are naturally load-balanced to account for network traffic. Our application is configured to:

- Dynamically scale with spikes in demand
- Pre-scale for larger volume offers ahead of schedule

Auto-scaling triggers include:

| Metric | Threshold |
|--------|-----------|
| CPU utilisation | ~80% of 1 vCPU |
| Memory utilisation | ~75% of 512MB |

## Reliability Features

### Health Checks

The `GET /healthcheck` endpoint allows Partners to monitor our API in a scalable way. Use it to:

- Verify the operational status of the PrimaryBid Connect API service
- Check the application's health and ability to connect to dependencies
- Proactively monitor and identify issues

### Webhooks

Webhooks eliminate the need for time-consuming "manual" polling. Available webhooks:

| Webhook | Purpose |
|---------|---------|
| **Offer Open** | Notification when an offer opens |
| **Offer Closed** | Notification when an offer closes |
| **Allocations Available** | Notification when allocations are ready |

By automatically pushing deal-related notifications in real time, API users receive information the moment an important event takes place.

### Continuous Monitoring

We constantly monitor and improve API performance through:

- Periodic load testing across the platform
- Automated end-to-end (E2E) testing in CI/CD pipelines
- Static analysis tooling and unit tests

### Testing Coverage

| Test Type | Purpose |
|-----------|---------|
| E2E Testing | Simulates complete API user journey scenarios |
| Multi-User Testing | Runs tests through multiple user groups |
| Interaction Testing | Checks how different users interact with the API |
| Regression Testing | Ensures processes work after changes |

### Alerts & Monitoring

- Instant notifications monitored 24/7 by on-call teams
- Quick incident handling with minimal Mean Time to Recovery
- Third-party dependency health monitoring
- Proactive risk mitigation for global outages

## API Performance Metrics

An indicator of API scalability is **Requests Per Second (RPS)**.

| Metric | Value |
|--------|-------|
| Current Limit | **150 RPS** |

This delivers a highly-performant API experience that is flexible enough to sustain business growth.

For more information, see [Rate Limits](rate-limits.md).

## See Also

- [Rate Limits](rate-limits.md) - API rate limiting details
- [Webhooks](webhooks.md) - Real-time notifications
- [Error Handling](http-error-codes.md) - Status monitoring
