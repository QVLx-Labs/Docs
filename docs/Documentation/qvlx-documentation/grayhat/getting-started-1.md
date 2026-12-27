---
title: Getting Started
excerpt: Open Grayhat and choose a tool from the header.
deprecated: false
hidden: false
icon: 🎩
metadata:
  robots: index
---
## Opening the tool

1. Open Grayhat in a browser.
2. Choose a tool from the header: Studio, Requirements, SBOM, or References.
3. No installation is required. Grayhat is static HTML, CSS, and JavaScript.

## Studio, first use

1. In the Studio, use the domain filter or the search field to find a template.
2. Click a template to load it. The canvas draws the components and the connections.
3. Click a component to select it. The right panel lists the dimensions that apply.
4. Click a dimension row to enable or disable it. The score updates immediately.
5. Use Harden Priority to enable every critical and high dimension, or Harden All to enable every applicable dimension.
6. Open the Report tab to see the posture summary, or export the design as JSON.

## Where data lives

Designs are stored in the browser under the key `grayhat-design`. Requirements are stored under `grayhat-reqs`. Nothing is uploaded. Use the export actions to keep copies outside the browser.

## Next

Continue with [Architecture Studio](/docs/grayhat-architecture-studio).
