# Data and Security

Source: https://docs.primarybid.fr/docs/overview/data-and-security

---

PrimaryBid uses best-in-class observability and security tools and measures to maintain the highest level of protection against API misuse and cyberattacks.

## Security Goals

Our security practices ensure that:

- All API requests we receive are from legitimate sources
- All API responses are valid and protected against exploitation

## Defence-in-Depth

We apply defence-in-depth through multiple security layers:

### Robust Information Security Programme

Our security programme adheres to the highest standards and practices, leveraging the **NIST Cybersecurity Framework (CSF)**.

### Secure Software Development

We develop our systems and software with security in mind throughout the software development lifecycle with continuous vulnerability assessment. We utilise best-in-class tools and processes from planning to deployment and operation.

### Security Observability

The process of monitoring and logging API usage, with:
- Behavioural insights
- Advanced threat-hunting capabilities

### Cloud Security & Compliance

Security is a shared responsibility in the cloud. We ensure:
- All resources and cloud service configurations follow best security practices
- Compliance with regulations and security frameworks
- Highly effective autonomous systems to monitor and respond to threats

### Network Security

- API environments and application tiers are segregated at the network layer
- Network access controls and dynamic firewalls
- Centralised Identity and Access Management (Identity being the new perimeter)

### Application Security

Security controls applied on multiple layers of the application ensure authorised and legitimate use of our APIs. We address all **OWASP Top 10** API security risks.

### Data Security

- Facilitates data integrity and granular access control
- Users cannot access API data they're not allowed to see

## Secure by Design

We abide by the **Secure, Private & Compliant-by-Design** paradigm, with specific strategies, tactics and patterns implemented at every level:

| Practice | Description |
|----------|-------------|
| **Encryption in Transit** | All data encrypted using TLS |
| **Encryption at Rest** | All stored data encrypted |
| **Partner Requirements** | Partners required to encrypt data at rest |
| **Least Privilege** | Minimum necessary permissions granted |
| **Role-Based Access** | Access based on predefined roles |
| **Network Shaping** | Endpoint connectivity strictly controlled |
| **Penetration Testing** | Regular external security assessments |
| **Audit Logging** | All activity logged across all systems |

Our engineering designs are difficult to compromise due to:
- Isolation of system functions
- Absence of exposure points
- Validation of communications

## Encryption in Transit

We use **Transport Layer Security (TLS)**, a widely adopted encryption-in-transit protocol. This cryptographic security layer encrypts data, blocking hackers from accessing sensitive information transmitted over the Internet.

With TLS, the API accomplishes three goals:

| Goal | Description |
|------|-------------|
| **Integrity** | Verifies data has not been altered by unauthorised parties |
| **Authenticity** | Confirms the identity of trusted parties exchanging information |
| **Privacy** | Creates a secure client/server channel, hiding data from third parties |

## Encryption at Rest

We utilise strong industry-standard encryption algorithms and secrets management to protect data in our data stores in all environments.

## IP Allowlisting, Authentication, and Authorization

All endpoints require authentication via **API keys** or **OAuth**.

To further mitigate security risks, we implement **IP allowlisting**:

1. Partners provide a list of IP addresses they use to access our servers
2. We authorise those IPs as trusted hosts
3. The API only accepts requests from those allowed IPs

This limits our attack surface and makes our API more resilient to cyber-attacks.

### Per-Request Authorization

Following REST API guidelines, we authenticate and authorise each API call, even if made by the same user.

## Access Management

We design processes and API access by following REST API principles:

| Principle | Description |
|-----------|-------------|
| **Least Privilege** | Users receive the minimum set of permissions required for their tasks |
| **Zero Trust** | No implicit trust for users or devices; full authentication required |
| **Role-Based Access Control (RBAC)** | Access granted based on predefined user roles |

## Penetration Testing

Instead of just following a traditional "one-off" approach, we continuously test and assess the security of our API infrastructure during design, build, and beyond delivery.

### Testing Approach

- In-house security testing teams
- Third-party penetration testing for cybersecurity risk assessment
- Simulated real-world cyber-attacks

### Areas Assessed

- Disclosure of confidential information
- Input validation flaws
- Code tampering
- Insufficient cryptography
- Broken authentication
- Improper platform usage

## See Also

- [Authentication](authentication.md) - API authentication methods
- [Rate Limits](rate-limits.md) - API usage limits
- [Error Handling](http-error-codes.md) - Security-related error responses
