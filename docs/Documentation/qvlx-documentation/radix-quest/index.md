---
title: Radix Quest
excerpt: >-
  **Private. Precise. Purposeful.** <br>Radix Quest is a browser-based
  calculator and unit converter developed by QVLX. It combines mathematical
  expression evaluation, number-base conversion, fixed-width integer operations,
  bitwise calculations, and physical unit conversions in one interface. 
  Designed for developers, engineers, students, and everyday users, Radix Quest
  provides tools for working with numbers without requiring a server-side
  calculation service.
deprecated: false
hidden: false
icon: 🧮
metadata:
  robots: index
---
## Features

| Feature               | Description                                              |
| --------------------- | -------------------------------------------------------- |
| Expression Calculator | Evaluate arithmetic and mathematical functions           |
| Number Bases          | Binary, octal, decimal, and hexadecimal                  |
| Integer Mode          | Fixed-width integer calculations using JavaScript BigInt |
| Bitwise Operations    | AND, OR, XOR, NOT, and bit shifts                        |
| Signed and Unsigned   | Interpret 8-, 16-, 32-, and 64-bit values                |
| Multi-Base Results    | Display results in multiple number systems               |
| Bit Visualization     | Inspect individual bits grouped into nibbles             |
| Unit Converter        | Convert between units in 15 categories                   |
| Calculation History   | Reuse or copy recent results                             |
| Themes                | Seven appearance modes, including automatic selection    |
| Privacy               | Calculations performed locally in the browser            |

## Application Sections

Radix Quest contains three main sections.

### Calculator

Evaluate mathematical expressions, switch between floating-point and integer modes, and inspect results in different number bases.

### Converter

Convert values between supported measurement units.

### Help

Review syntax tips, supported functions, number prefixes, and integer-mode behavior.

## Calculator Modes

### Floating-Point

The default mode uses JavaScript Number arithmetic.

It supports:

- Arithmetic
- Exponentiation
- Trigonometric functions
- Logarithms
- Square roots
- Mathematical constants
- Min/max and rounding functions

### Integer / Bitwise

Integer mode uses JavaScript BigInt with configurable fixed-width masking.

It supports:

- Integer arithmetic
- Binary and hexadecimal calculations
- Bitwise operators
- Signed and unsigned interpretations
- Bit shifts
- Fixed-width overflow behavior

## Supported Number Bases

| Base | Name        | Example  |
| ---- | ----------- | -------- |
| 2    | Binary      | `0b1010` |
| 8    | Octal       | `0o12`   |
| 10   | Decimal     | `10`     |
| 16   | Hexadecimal | `0xA`    |

The calculator supports automatic recognition of prefixed integer literals.

## Unit Conversion Categories

Radix Quest includes:

1. Length
2. Mass
3. Time
4. Temperature
5. Area
6. Volume
7. Speed
8. Pressure
9. Energy
10. Power
11. Angle
12. Frequency
13. Force
14. Torque
15. Data

The Data category distinguishes decimal units such as MB from binary units such as MiB.

## Privacy and Local Processing

Radix Quest's calculation and conversion functions run in browser JavaScript.

The supplied calculator source does not send entered expressions or conversion values to a calculation server.

The interface states:

> Built for a more private web. No tracking, no external requests.

The supplied HTML also includes an advertisement script and a QVLX website link. The privacy statement should therefore be understood in the context of the application implementation and its deployed resources, rather than as an independently audited guarantee about all browser network activity.

## Getting Started

Open Radix Quest, select Calculator or Converter, enter a value, and view the result.

For detailed instructions, continue to the Quickstart Guide.

## Documentation Sections

- Quickstart Guide
- Mathematical Expressions and Functions
- Number Bases and Integer Modes
- Bitwise Operations
- Unit Converter
- Themes and Calculation History
- Privacy, Limitations, and Troubleshooting
