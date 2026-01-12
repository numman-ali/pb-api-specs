# Special Purpose Acquisition Company (SPAC)

Source: https://docs.primarybid.fr/docs/terms/spac/

---

## Definition

A SPAC is formed with the purpose of raising capital through an initial public offering (IPO) in order to acquire an existing company. In simple terms, a SPAC is a "blank check" or "shell" company created to find and acquire a target company.

## How SPACs Work

```
1. SPAC IPO → 2. Capital Raised → 3. Target Search → 4. Acquisition (De-SPAC) → 5. Operating Company
```

| Phase | Description |
|-------|-------------|
| **Formation** | Sponsors create the SPAC |
| **IPO** | SPAC raises capital from investors |
| **Search Period** | SPAC identifies acquisition target (typically 18-24 months) |
| **De-SPAC** | SPAC merges with target company |
| **Post-Merger** | Combined entity trades as operating company |

## Key Terms

| Term | Description |
|------|-------------|
| **Sponsor** | Management team that creates and runs the SPAC |
| **Trust Account** | Where IPO proceeds are held until acquisition |
| **De-SPAC** | Process of merging SPAC with target company |
| **Re-IPO** | Target company becomes publicly traded through the merger |

## Re-IPO / De-SPAC Process

The re-IPO (or de-SPAC) process occurs once the SPAC has:
1. Completed its IPO
2. Raised funds
3. Successfully negotiated an acquisition agreement

The target company merges with the SPAC to become a new publicly traded company, subject to approval by SPAC shareholders.

## PrimaryBid Context

PrimaryBid provides access to SPAC offerings, including both initial SPAC IPOs and subsequent de-SPAC transactions.

## API Representation

SPAC offers appear with `offerType: "spac"` or `offerSubType: "spac_ipo"`:

```json
{
  "offerType": "ipo",
  "offerSubType": "spac_ipo",
  "details": {
    "type": "ipo",
    "subType": "spac"
  }
}
```

## See Also

- [IPO](initial_public_offering.md) - Traditional IPO process
- [Offer](offer.md) - All investment opportunities
- [Glossary Index](INDEX.md) - All terms
