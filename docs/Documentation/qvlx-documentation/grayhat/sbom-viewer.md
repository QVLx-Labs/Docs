---
title: SBOM Viewer
excerpt: >-
  Load a CycloneDX or SPDX JSON software bill of materials. The viewer lists
  components with name, version, license, and package URL.
deprecated: false
hidden: false
icon: 🎩
metadata:
  robots: index
---
## Completeness checks

| Check      | What it reports                                |
| ---------- | ---------------------------------------------- |
| Version    | Percentage of components with a version string |
| License    | Percentage of components with a license        |
| PURL       | Percentage of components with a package URL    |
| Incomplete | Count of components missing version or license |

Incomplete rows are highlighted. License distribution is shown as chips above the table. Filter by text. Export CSV downloads the component table.

## What it does not do

Grayhat does not query vulnerability databases. It does not match components against CVE feeds. It does not claim that any component is exploitable.

The question it answers is the practical one raised by software supply-chain practice and by work associated with the NC State Secure Computing Institute and S3C2, and by operational SBOM tools such as Dark Sky Technology’s Bulletproof Trust: is the bill usable, and what is missing?

## Next

Continue with [Reference Index](/docs/grayhat-references).
