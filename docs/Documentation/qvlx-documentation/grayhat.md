---
title: GrayHat
excerpt: >-
  Design-time security toolkit for embedded systems.
  <br><br>[grayhat.sh](https://grayhat.sh)
deprecated: false
hidden: false
icon: 🎩
metadata:
  robots: index
---
# Welcome

Grayhat is a browser-based toolkit for people who build or review embedded systems. It brings four activities into one place: modeling an architecture and its hardening choices, tracking requirements you already have, inspecting a software bill of materials for completeness, and locating the public primary sources that govern the work.

It is intended for architecture reviews, early design decisions, and the preparation of materials that will later be reviewed by specialists.

## Features at a Glance

| Tool | What it does |
| --- | --- |
| Architecture Studio | 87 system templates across 10 domains, 160 hardening dimensions, canvas, score, harden, gaps, snapshot, and a posture report |
| Requirements and Evidence | Import or write requirements, track status and evidence, calculate coverage from what you mark met |
| SBOM Viewer | Load CycloneDX or SPDX, check completeness for version, license, and PURL, export CSV |
| Reference Index | Links to NIST, IEC, PSA Certified, OWASP, CVE, FDA, EU CRA, UN R155, and related primary sources |

## Getting Started

1) Open Grayhat.  
2) Choose a tool from the header: Studio, Requirements, SBOM, or References.  
3) In the Studio, filter by domain or search, then click a template to load it.  
4) Select a component on the canvas to see the dimensions that apply.  
5) Enable or disable dimensions, or use Harden Priority or Harden All.  
6) Open the Report tab or export the design, the project, or a Markdown report.  

No installation is required. Grayhat is static HTML, CSS, and JavaScript.

## Architecture Studio

The Studio opens on a catalog of system templates. Each template is a graph of components and the connections between them, with a realistic initial set of enabled dimensions.

| Domain | Templates |
| --- | --- |
| Automotive | 12 |
| Medical | 12 |
| Industrial | 13 |
| Energy | 10 |
| IoT | 10 |
| Aerospace | 6 |
| Networking | 6 |
| Consumer | 6 |
| Building | 5 |
| Payment | 5 |

### Canvas

Click a template to load it. The canvas draws each component as a node and each connection as a line. Solid lines are marked encrypted. Dashed lines are not. Click a node to select it.

Component types include MCU, secure element, sensor, radio, storage, interface, power, external, FPGA, and DSP.

### Dimensions and severity

With a component selected, the right panel lists the hardening dimensions that apply to that component type. Each dimension has a category, a severity, a short description, a mitigation, and a reference to a standard or guidance document. Filter by category or by text. Click a row to enable or disable it.

| Severity | Examples |
| --- | --- |
| Critical | Secure boot, authenticated updates, locked debug |
| High | Memory protection, quality RNG, tamper detection |
| Medium | Measured boot, SBOM publication, secure logging |
| Low | Additional measures that complete the model |

### The score

The posture score is derived from the ratio of enabled dimensions to applicable dimensions, with penalties for remaining critical and high gaps. A higher score means more of the applicable catalog is enabled and fewer high-severity gaps remain.

The score describes the model. It is not a measurement of a device.

## Working a design

| Control | What it does |
| --- | --- |
| Harden Priority | Enables every critical and high dimension on every component. Marks SPI, I2C, and UART as encrypted and authenticated. Medium and low stay unchanged. |
| Harden All | Enables every applicable dimension, including medium and low, and encrypts the same buses. |
| Harden (component) | Applies priority hardening to the selected component only. |
| Gaps | Shows only dimensions that are still off for the selected component. |
| Snapshot | Remembers the current score. The header shows the delta as you edit. |
| Save | Writes the design to this browser under the key `grayhat-design`. It is not uploaded. |
| Design | Downloads the architecture as JSON. |
| Project | Downloads the design together with the current requirements list. |
| Import | Loads a Design or Project JSON file back into the Studio. |
| Report | Opens the posture report. Export writes it as Markdown. |

## The posture report

The Report tab and the Export action produce a structured view of the current model.

| Section | Contents |
| --- | --- |
| Summary | System name, domain, score, coverage, and a short narrative |
| Standards alignment | For each referenced standard: covered, total, and high or critical gaps |
| Attack paths | Unencrypted SPI, I2C, or UART links that touch a secure element or storage |
| Category coverage | Enabled versus applicable dimensions, grouped by category |
| Findings | Every critical and high gap: name, description, mitigation, and standard |

The Markdown export ends with a line stating that the report was generated by Grayhat and that the analysis is design-time only.

## Requirements and Evidence

Track requirements you define or import. Grayhat does not invent requirements and does not judge whether evidence is sufficient. That remains your determination.

Data is stored in this browser under the key `grayhat-reqs` until you export it.

| Action | What it does |
| --- | --- |
| Add requirement | Appends a row and scrolls it into view. Edit ID, text, source, evidence, notes, and status. |
| Statuses | Not started, In progress, Met, N/A. Coverage is met divided by applicable (total minus N/A). |
| Import JSON | Expects an array of objects with id, text, source, status, evidence, and notes. |
| Import CSV | Expects a header row with those column names. |
| Export JSON | Downloads the current list. |
| Export report | Downloads a Markdown coverage summary. |

Filter by text or by status to focus the list. The Project export from the Studio includes the current requirements list together with the design.

## SBOM Viewer

Load a CycloneDX or SPDX JSON software bill of materials. The viewer lists components with name, version, license, and package URL. It reports the share of components that have a version, a license, and a PURL, and counts incomplete rows. Incomplete rows are highlighted. License distribution is shown as chips. Filter by text. Export CSV downloads the component table.

| Check | What it reports |
| --- | --- |
| Version | Percentage of components with a version string |
| License | Percentage of components with a license |
| PURL | Percentage of components with a package URL |
| Incomplete | Count of components missing version or license |

This follows the practical question raised by software supply-chain practice: is the bill usable, and what is missing? It is consistent with completeness concerns in work associated with the NC State Secure Computing Institute and S3C2, and with operational SBOM tools such as Dark Sky Technology’s Bulletproof Trust.

Grayhat does not query vulnerability databases. It does not match components against CVE feeds. It does not claim that any component is exploitable.

## Reference Index

A map of public primary sources. Each card links to the source. Some cards note the typical artifact the document supports and the regimes it relates to. Search and filter by category. The index is a pointer. It is not a substitute for the documents.

| Category | Sources |
| --- | --- |
| NIST | SP 800-193 Platform Firmware Resiliency, IR 8259 IoT Device Cybersecurity, SP 800-53, SP 800-218 SSDF |
| IEC | IEC 62443 series, IEC 81001-5-1 |
| PSA Certified | Arm Platform Security Architecture |
| OWASP | IoT Project, ASVS, Top 10 |
| CVE and NVD | The CVE Program and the National Vulnerability Database |
| SBOM formats | CycloneDX and SPDX specifications |
| Regimes | FDA cybersecurity guidance, EU Cyber Resilience Act, UN Regulation No. 155 |
| Practice | MISRA, SEI CERT C Coding Standard, Arm TrustZone |

## Data and hosting

Grayhat is static HTML, CSS, and JavaScript. Upload the files to the root of a static host and point grayhat.sh at it. There is no server and no database.

Designs are stored in the browser under `grayhat-design`. Requirements are stored under `grayhat-reqs`. Clearing site data removes them. Use Design, Project, and the requirements export actions to keep copies outside the browser.

## Limits

Scores and findings describe the model you configured. They are not a measurement of a physical device, a firmware image, or a deployed system. Templates and dimensions are starting points for design review. They are not certification evidence and they are not a complete threat model.

Use Grayhat to structure a review, record decisions, and prepare materials. Use specialists, formal methods, and the primary sources themselves for anything that will be submitted to a regulator or relied on as assurance.

## Documentation

Continue with:

1) Getting Started  
2) Architecture Studio  
3) Working a design  
4) The posture report  
5) Requirements and Evidence  
6) SBOM Viewer  
7) Reference Index  
8) Data, hosting, and limits  

> Important:  
> Grayhat is a design-time tool. Scores describe the model you set. They are not a measurement of a real device. For product, compliance, and engineering work, see [qvlx.com](https://www.qvlx.com).