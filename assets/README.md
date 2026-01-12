# Assets Directory

This directory contains all images and visual assets extracted from the PrimaryBid Developer Portal documentation.

**Total Assets:** 9 images (3 SVG, 4 WebP, 2 PNG)
**Extraction Date:** 2026-01-12

---

## Image Inventory

### Landing Page Icons (3 SVG files)

Feature icons illustrating the three main API services:

| File | Alt Text | Usage | Size |
|------|----------|-------|------|
| `pb-what-can-you-do-icon-1.svg` | Offers Service Icon | Illustrates the Offers service | SVG |
| `pb-what-can-you-do-icon-2.svg` | Subscriptions Service Icon | Illustrates the Subscriptions service | SVG |
| `pb-what-can-you-do-icon-3.svg` | Allocations Service Icon | Illustrates the Allocations service | SVG |

**Used in:** [docs/landing-page.md](../docs/landing-page.md)

---

### Partner Logos (4 WebP files)

Logos of integration partners, available in both dark and light themes:

| File | Alt Text | Theme | Partner |
|------|----------|-------|---------|
| `pb-partner-bourse-direct-bright.webp` | Bourse Direct | Light | Bourse Direct |
| `pb-partner-bourse-direct-dark.webp` | Bourse Direct | Dark | Bourse Direct |
| `pb-partner-easybourse-bright.webp` | Easybourse | Light | Easybourse |
| `pb-partner-easybourse-dark.webp` | Easybourse | Dark | Easybourse |

**Used in:** [docs/landing-page.md](../docs/landing-page.md)

---

### Documentation Diagrams (2 PNG files)

Key diagrams and banners used throughout the documentation:

| File | Alt Text | Usage | Dimensions |
|------|----------|-------|------------|
| `introduction-banner-ac932bc73a2edc5b8a8c537504b33cd5.png` | PrimaryBid ConnectAPI | Header banner for introduction page | PNG |
| `data-flow-diagram-ee715e6d7d699623677638cb83a9fa75.png` | Data flow diagram | Illustrates API data flow architecture | PNG |

**Used in:**
- Introduction banner: [docs/overview/introduction.md](../docs/overview/introduction.md)
- Data flow diagram: [docs/overview/data-flow-overview.md](../docs/overview/data-flow-overview.md)

---

## File Reference Map

### By Document

| Document | Images Used | Count |
|----------|-------------|-------|
| `docs/landing-page.md` | All 3 service icons + all 4 partner logos | 7 |
| `docs/overview/introduction.md` | Introduction banner | 1 |
| `docs/overview/data-flow-overview.md` | Data flow diagram | 1 |
| **Total** | | **9** |

### By Type

| Type | Count | Format | Purpose |
|------|-------|--------|---------|
| Service Icons | 3 | SVG | Feature illustration |
| Partner Logos | 4 | WebP | Branding/trust signals |
| Documentation Images | 2 | PNG | Diagrams and banners |
| **Total** | **9** | Mixed | Various |

---

## Source Information

All images were extracted from the official PrimaryBid Developer Portal:

**Base URL:** https://docs.primarybid.fr/

**Image Sources:**
- Service icons: `/img/pb-what-can-you-do-icon-*.svg`
- Partner logos: `/img/pb-partner-*-*.webp`
- Documentation images: `/assets/images/*-*.png`

---

## Usage in Documentation

All images are referenced using **relative paths** from their respective markdown files:

### From docs/landing-page.md:
```markdown
![Offers Service Icon](../assets/pb-what-can-you-do-icon-1.svg)
![Bourse Direct](../assets/pb-partner-bourse-direct-bright.webp)
```

### From docs/overview/*.md files:
```markdown
![PrimaryBid ConnectAPI](../../assets/introduction-banner-ac932bc73a2edc5b8a8c537504b33cd5.png)
![Data Flow Diagram](../../assets/data-flow-diagram-ee715e6d7d699623677638cb83a9fa75.png)
```

---

## No External Dependencies

✅ **All images are self-contained** - No external URLs required
✅ **Offline capable** - Documentation works without internet connection
✅ **Version controlled** - Images can be tracked in git
✅ **Fast loading** - Local file access only

---

## Image Formats

### SVG (Scalable Vector Graphics)
- **Files:** Service icons (3 files)
- **Benefits:** Scalable, small file size, crisp at any resolution
- **Usage:** Icons and simple graphics

### WebP (Web Picture format)
- **Files:** Partner logos (4 files)
- **Benefits:** Modern format, good compression, supports transparency
- **Usage:** Photographic images and complex graphics

### PNG (Portable Network Graphics)
- **Files:** Documentation diagrams (2 files)
- **Benefits:** Lossless compression, wide compatibility
- **Usage:** Screenshots, diagrams, and complex images

---

## Extraction Metadata

**Extraction Tool:** Playwright browser automation
**Method:** Direct HTTP download from rendered page
**Verification:** All 9/9 images successfully downloaded
**Integrity:** Files match source (no compression or modification)

See [image-inventory.json](image-inventory.json) for detailed extraction metadata.

---

## File Sizes

```bash
# To check actual file sizes:
ls -lh assets/*.svg assets/*.webp assets/*.png
```

---

## License & Attribution

All images are property of PrimaryBid and extracted from their official Developer Portal for documentation purposes.

**Original Source:** https://docs.primarybid.fr/
**Copyright:** PrimaryBid
**Usage:** Integration reference and documentation

---

**Last Updated:** 2026-01-12
**Total Assets:** 9 files
**Status:** ✅ Complete - All images extracted and integrated
