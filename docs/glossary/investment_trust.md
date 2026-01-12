# Investment Trust

Source: https://docs.primarybid.fr/docs/terms/investment_trust/

---

## Definition

An investment trust (also called an investment company or a closed-ended fund) is a public limited company - just like others listed on a stock exchange - that aims to make money by investing in other companies or assets.

## Key Characteristics

| Feature | Description |
|---------|-------------|
| **Structure** | Public limited company |
| **Listing** | Traded on stock exchange |
| **Shares** | Fixed number (closed-ended) |
| **Price** | Can trade at premium or discount to NAV |
| **Management** | Professional fund manager |

## Closed-End vs Open-End Funds

| Aspect | Investment Trust (Closed-End) | Open-End Fund (OEIC/Unit Trust) |
|--------|------------------------------|----------------------------------|
| **Shares** | Fixed number | Created/redeemed on demand |
| **Price** | Market price (may differ from NAV) | NAV-based |
| **Gearing** | Can borrow to invest | Cannot borrow |
| **Trading** | On exchange | Direct with fund |

## PrimaryBid Context

Investment trusts are a sub-category of offers on PrimaryBid. When investment trusts raise additional capital, retail investors can participate through the PrimaryBid platform.

## API Representation

Investment trust offers may appear as:

```json
{
  "offerType": "investment_trust",
  "details": {
    "type": "investment_trust"
  },
  "issuer": {
    "issuerType": "investment_trust",
    "sector": "Investment Trusts"
  }
}
```

## Common Investment Trust Sectors

- Infrastructure
- Private Equity
- Real Estate
- Emerging Markets
- Technology
- Healthcare

## See Also

- [Offer](offer.md) - All investment opportunities
- [IPO](initial_public_offering.md) - How investment trusts first list
- [Follow-on](follow_on.md) - How investment trusts raise additional capital
- [Glossary Index](INDEX.md) - All terms
