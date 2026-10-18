---
title: Radix Quest Quickstart Guide
excerpt: Get started with the Radix Quest calculator and unit converter.
deprecated: false
hidden: false
icon: 🧮
metadata:
  robots: index
---
## Step 1 — Choose a Tool

At the top of the application, select one of the available tabs.

| Tab        | Purpose                                              |
| ---------- | ---------------------------------------------------- |
| Calculator | Mathematical expressions and programmer calculations |
| Converter  | Physical and digital unit conversions                |
| Help       | Syntax reference and usage tips                      |

The Calculator tab is selected initially.

## Step 2 — Calculate an Expression

In the **Expression** field, enter:

```text
2*(3+5)
```

Click **Evaluate** or press Enter.

Result:

```text
16
```

### Additional Examples

```text
sqrt(144)
```

Result:

```text
12
```

```text
sin(pi/6)
```

Result:

```text
0.49999999999999994
```

Trigonometric calculations use floating-point arithmetic, so some results contain small rounding differences.

## Step 3 — Work with Number Bases

Enter:

```text
0xFF + 0b1010
```

The hexadecimal value `0xFF` represents 255, and the binary value `0b1010` represents 10.

Result:

```text
265
```

Select **Show all bases** from Primary display base to view the result in decimal, hexadecimal, octal, and binary.

## Step 4 — Enable Integer Mode

Change **Mode** from Floating-point to:

**Integer / Bitwise**

Additional settings become available:

- Bit width
- Signed interpretation

The supported bit widths are 8, 16, 32, and 64 bits.

### Example

Configure:

```text
Mode: Integer / Bitwise
Bit width: 8-bit
Signed: Enabled
Expression: 255
```

Decimal result:

```text
-1
```

The underlying 8-bit pattern is:

```text
1111 1111
```

Disable Signed to interpret the same bits as:

```text
255
```

## Step 5 — Try a Bitwise Expression

In Integer / Bitwise mode, enter:

```text
0b1010 & 0b1100
```

Result:

```text
8
```

Binary representation:

```text
0b1000
```

Other supported operators include:

```text
|
xor
~
<<
>>
```

## Step 6 — Convert Units

Select the **Converter** tab.

Choose a category such as Length.

Then configure:

```text
From: m
To: ft
Amount: 10
```

The converted result is approximately:

```text
32.80839895
```

Conversions update as the amount or selected units change.

## Step 7 — Swap Units

Click **Swap** to exchange the From and To units.

For example:

```text
From: m
To: ft
```

becomes:

```text
From: ft
To: m
```

The amount remains available for recalculation.

## Step 8 — Review Calculation History

The Calculator section includes a History panel.

Each successful calculation adds an entry.

Use:

- **↺ Use** to restore an expression.
- **Copy** to copy its displayed result.
- **Clear history** to remove the session's history.

History is limited to 30 entries and is stored in application memory.

## Step 9 — Change the Theme

Use the Theme selector in the upper-right area.

Available choices:

- Auto (system)
- Nocturne
- Aurora Prism
- Cyber Violet
- Ocean Glass
- Terminal Mono
- Paper Ivory

The selected theme is saved in browser localStorage.

## Step 10 — Clear the Calculator

Click **Clear** to remove the current expression and result.

This does not automatically clear calculation history.

Use **Clear history** separately when needed.

## Next Steps

Explore mathematical functions, number-base interpretation, signed and unsigned integers, bitwise operations, and the full unit-conversion catalog.
