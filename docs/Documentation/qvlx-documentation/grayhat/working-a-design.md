---
title: Working a Design
excerpt: >-
  Controls for changing a loaded template, recording the score, and exporting
  the result.
deprecated: false
hidden: false
icon: 🎩
metadata:
  robots: index
---
## Controls

| Control            | What it does                                                                                                                                          |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Harden Priority    | Enables every critical and high dimension on every component. Marks SPI, I2C, and UART as encrypted and authenticated. Medium and low stay unchanged. |
| Harden All         | Enables every applicable dimension, including medium and low, and encrypts the same buses.                                                            |
| Harden (component) | Applies priority hardening to the selected component only.                                                                                            |
| Gaps               | Shows only dimensions that are still off for the selected component.                                                                                  |
| Snapshot           | Remembers the current score. The header shows the delta as you edit.                                                                                  |
| Save               | Writes the design to this browser under the key `grayhat-design`. It is not uploaded.                                                                 |
| Design             | Downloads the architecture as JSON.                                                                                                                   |
| Project            | Downloads the design together with the current requirements list.                                                                                     |
| Import             | Loads a Design or Project JSON file back into the Studio.                                                                                             |

## Using Snapshot

Click Snapshot before a Harden action or before a review discussion. As you edit, the header shows the score change from that baseline.

## Using Gaps

Check Gaps in the dimension panel to show only dimensions that are still off for the selected component. This is the fastest way to see what remains.

## Next

Continue with [The Posture Report](/docs/grayhat-posture-report).
