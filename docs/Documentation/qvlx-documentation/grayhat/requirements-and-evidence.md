---
title: Requirements and Evidence
excerpt: >-
  Track requirements you define or import. Grayhat does not invent requirements
  and does not judge whether evidence is sufficient. That remains your
  determination.
deprecated: false
hidden: false
icon: 🎩
metadata:
  robots: index
---
Data is stored in this browser under the key `grayhat-reqs` until you export it.

## Actions

| Action          | What it does                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------- |
| Add requirement | Appends a row and scrolls it into view. Edit ID, text, source, evidence, notes, and status.  |
| Statuses        | Not started, In progress, Met, N/A. Coverage is met divided by applicable (total minus N/A). |
| Import JSON     | Expects an array of objects with id, text, source, status, evidence, and notes.              |
| Import CSV      | Expects a header row with those column names.                                                |
| Export JSON     | Downloads the current list.                                                                  |
| Export report   | Downloads a Markdown coverage summary.                                                       |

## Coverage

Coverage is calculated as the number marked Met divided by the number of applicable requirements (total minus N/A). The percentage and counts are shown at the top of the view.

## Filtering

Filter by text or by status to focus the list. Delete removes a row. Changes are written to the browser as you work.

The Project export from the Studio includes the current requirements list together with the design.

## Next

Continue with [SBOM Viewer](/docs/grayhat-sbom).
