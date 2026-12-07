---
title: Auto Gift Box
description: Automatically collect embers and items from the FGO present box using FGA Preview. Select the item types to collect. The script reads stack sizes with OCR and filters large stacks.
tags:
  - scripts
  - gift box
  - present box
  - embers
  - automation
search:
  boost: 2
---

# Auto Gift Box (Present Box)

Automatically collects your selected item types from the gift box (present box).

## Overview

The Gift Box script collects only the item types that you select in the script settings. It uses OCR to read stack sizes. It filters stacks by your preferences, so you collect only what you need.

## How to Start

1. Open the **Present Box** screen in the game
2. The script detects the gift box screen when one of your selected item types is visible:
   - Gold XP cards (embers) are visible in the list
   - Silver XP cards are visible
   - 5-star gold XP cards are visible
3. Make sure the gift box has items to collect

## Workflow

```mermaid
flowchart TD
    A[Start Gift Box Script] --> B[Locate the First Selected Item<br/>Gold, Silver, or 5-Star XP]
    B --> C[Selection Iteration]
    C --> D[Scan Visible Items]
    D --> E[For Each Checkbox:<br/>• Check item type against your selection<br/>• Read stack count<br/>• Apply size filter<br/>• Select if valid]
    E --> F[Scroll Down List]
    F --> G[Check End of List]
    G -->|More| C
    G -->|End| H[Receive Selected Items]
    H --> I[Check if Can Select More Items]
    I --> J[Exit or Return to Lottery]
```

## Key Features

### Item Type Selection

- The setup screen shows one selectable card for each item type
- Each card shows the item icon and the localized item name
- The default selection is all item types
- The screen keeps at least one item type selected
- **Reset to default** selects all item types again
- The selection is a per-server preference
- The Lottery settings screen shows the same item selection

| Item | Type |
| --- | --- |
| ![Fire of Wisdom](https://static.atlasacademy.io/JP/Faces/f_97703000.png) Fire of Wisdom | Silver XP |
| ![Blaze of Wisdom](https://static.atlasacademy.io/JP/Faces/f_97704000.png) Blaze of Wisdom | Gold XP |
| ![Hellfire of Wisdom](https://static.atlasacademy.io/JP/Faces/f_97705000.png) Hellfire of Wisdom | 5-star Gold XP |

The table shows the English names. The app shows the names in your app language.

### Ember Detection

- Identifies gold 4-star embers
- Identifies silver 3-star embers
- Identifies gold 5-star embers
- Uses OCR to read stack sizes (for example, "x50")

### Stack Size Filtering

- Selects only stacks within your configured maximum size
- Skips large stacks you want to keep

### Gold Ember Counting

- Tracks the total gold embers selected
- Stops when it reaches your configured limit

### Server-Specific Adjustments

- Adjusts detection regions for each game server
- Supports JP, EN, KR, TW, and CN servers

## Settings

| Setting                             | Description                                                   |
| ----------------------------------- | ------------------------------------------------------------- |
| Items to Collect                    | The item types to collect (default: all item types)           |
| Max Gold Ember Stack Size           | Maximum stack size to select (larger stacks skipped)          |
| Max Gold Ember Total Count          | Maximum total gold embers to collect                          |
| Loop Into Lottery After Present Box | Return to lottery after collection (when called from lottery) |

![Gift Box Dialog](<../assets/scripts/Gift-Box.png>)

## Exit Reasons

The script stops and notifies you when one of these conditions occurs:

| Exit Reason                | Description                                                         |
| -------------------------- | ------------------------------------------------------------------- |
| **No Embers Found**        | The script found no embers in the gift box                          |
| **Cannot Select Any More** | The script reached the selection limit or found no more valid items |
| **Return to Lottery**      | The script collected the embers and returns to the lottery script   |

## Selection Algorithm

For each item in the gift box:

```text
┌─────────────────────────────────────────┐
│     Is Item Checkbox Visible?           │
└─────────────────────┬───────────────────┘
                      │ Yes
                      ▼
┌─────────────────────────────────────────┐
│   Check Icon Region for Ember Type      │
│   • Only checks your selected types     │
│   • Gold 4★ XP?                         │
│   • Silver 3★ XP?                       │
│   • Gold 5★ XP?                         │
└─────────────────────┬───────────────────┘
                      │ Ember Found
                      ▼
┌─────────────────────────────────────────┐
│   Read Stack Count Using OCR            │
│   (Extract number from "x50" etc.)      │
└─────────────────────┬───────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────┐
│   Is Stack Size ≤ Max Stack Size?       │
└─────────────────────┬───────────────────┘
                      │ Yes
                      ▼
┌─────────────────────────────────────────┐
│   Select Item and Add to Count          │
└─────────────────────────────────────────┘
```

## Usage with Lottery

When the lottery script detects a full present box, it can automatically start the Gift Box script:

1. **Lottery detects a full present box**
2. **Opens the gift box**
3. **Gift Box script collects embers**
4. **Returns to lottery** (if enabled)
5. **Continues spinning**

## Tips for Best Results

1. **Set appropriate stack size limits** to skip large stacks you want to keep
2. **Set gold ember limits** to avoid collecting too many
3. **Clear non-ember items manually** if they block embers
4. **Make sure embers are visible** at the start of the gift box list
5. **Deselect item types you do not need** to skip them completely

## Technical Notes

- The script selects at most 99 items per batch
- Uses 3 consecutive null checks to detect the end of the list
- Scrolls through the list to find all valid items
- Handles connection retries automatically
