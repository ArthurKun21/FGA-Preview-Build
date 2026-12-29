---
title: Friend Point Gacha
description: Perform Friend Point summons automatically in Fate/Grand Order with FGA Preview. Continuous FP summons with inventory management and redirects to the sell menu or CE enhancement.
tags:
  - scripts
  - gacha
  - friend points
  - automation
  - summons
search:
  boost: 2
---

# Friend Point Gacha

Runs Friend Point (FP) summons automatically in the Friend Point gacha screen.

## Overview

The script performs FP summons continuously. It uses the 10x and 100x summon buttons. It counts each summon press as one roll. When your inventory becomes full, the script can open the sell menu or the CE Enhancement screen.

## How to Start

1. Open the **Friend Point Summon** screen in the game.
2. Check for the first summon banner, daily banner, or 10x or 100x continue button.
3. Tap the floating play button.
4. Check the roll limit and the action for a full inventory.
5. Select **Start**.

The **Sell** button alone does not open this launcher. FGA checks that button during a run.

![Friend Point Gacha](<../assets/scripts/Friend-Point-Gacha.png>)

![Friend Point Gacha to CE EXP Bomb](<../assets/scripts/Friend-Point-Gacha-To-CE-EXP-Bomb.png>)

## Workflow

```mermaid
flowchart TD
    A[Start FP Gacha Script] --> B[Check Current State]
    B --> C{State?}
    C -->|Connection Error| D[Click Retry]
    C -->|Inventory Full| E[Handle Full Inventory]
    C -->|First Summon Available| F[Perform First 100x Summon]
    C -->|Daily Free Summon Available| G[Perform Daily Free Summon]
    C -->|Continue Button Visible| H[Perform Next Roll]
    C -->|Sell Button Visible| I[Verify FP with Up to 3 Trial Rolls]
    C -->|No State Matches| J[Click Skip Area to Fast-Forward Results]
    D --> B
    F --> B
    G --> B
    H --> B
    J --> B
    I -->|FP Still Available| B
    I -->|FP Is Out| K[Redirect to Sell or Exit]
    E -->|CE Bomb Enabled| L[Run CE Bomb Script]
    E -->|Redirect to Sell| M[Open Sell Menu]
    E -->|No Option Enabled| N[Exit: Inventory Full]
    H -->|Limit Reached| K
    L --> O[Auto CE EXP Bomb Takes Over]
    M --> P[Exit: Successfully Redirect]
    K --> P
```

The diagram describes possible actions. The frequency of each check can change during the run.

## Key Features

### Roll Limit

- The **Limit number of rolls** setting stops the script after a set number of rolls. You can set a value from 1 to 999. The default value is 1
- A roll is one summon press. Each 10x or 100x summon counts as one roll
- When the script reaches the limit, it opens the sell menu if **Redirect to Sell** is on. Otherwise, it stops and shows a "Rolled N times" notification

> [!NOTE]
> The roll limit and the CE bomb option cannot be on at the same time. When you enable the roll limit, the app turns off the CE bomb option.

### Inventory Full Handling

When the inventory becomes full, the script does one of these actions:

1. **CE Enhancement** - The script opens the CE Enhancement screen and runs the CE bomb script ([Auto CE EXP Bomb](auto-ce-exp-bomb.md))
2. **Sell Menu** - The script opens the sell menu
3. **Stop** - The script stops and shows an "Inventory Full." notification

FGA starts CE enhancement only if you enable **CE Bomb** and the game reports a full CE inventory.
If FGA cannot identify the enhancement screen, it stops.

> [!WARNING]
> **Redirect to Sell** and the CE bomb option are incompatible. Enable only one of them.

### Friend Point Verification

When FGA detects **Sell**, it tries up to three more rolls to check whether you have enough Friend Points.

- If a trial roll starts, Friend Points are still available. The script resumes summoning
- If no trial roll starts, the script opens the sell menu or stops with a "Ran out of Friend Points." notification

### Connection Retry

The script detects connection errors. It clicks the retry button automatically.

## Settings

The app stores these settings separately for each game server.

| Setting                                                                                   | Description                                                                              |
| ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Limit number of rolls                                                                     | Stop the script after a set number of rolls. The counter accepts values from 1 to 999    |
| Redirect to Sell after summon?                                                            | Open the sell menu when the script reaches the roll limit, when Friend Points are gone, or when the inventory is full |
| CE Bomb (NA and JP, including Better FGO) | Open CE enhancement when FGA detects a full CE inventory. |

Select **Show CE Bomb Settings** to review the target, fodder, and filter choices.
If both redirect options are on, the launcher warns you. Disable the option you do not want.
The script checks the CE condition before the sell option. It never sells items for you.

## Exit Reasons

The script stops and notifies you when one of these conditions occurs:

| Exit Reason                              | Notification                                                            | Description                                                                     |
| ---------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Inventory Full**                       | "Inventory Full."                                                       | The inventory is full. No redirect option is on                                 |
| **Ran Out of Friend Points**             | "Ran out of Friend Points."                                             | No Friend Points remain. **Redirect to Sell** is off                            |
| **Roll Limit Reached**                   | "Rolled N times"                                                        | The script reached the roll limit. **Redirect to Sell** is off                  |
| **Reached Sell Banner**                  | "Successfully Redirect."                                                | The script opened the sell menu. This exit is normal                            |
| **Sell banner missing** | `Unable verify the redirect.` | FGA could not identify the sell menu. |
| **CE enhancement unavailable** | `Unable to verify if reached the CE Enhancement Screen, exiting early` | FGA could not identify the enhancement screen after the inventory filled. |

> [!NOTE]
> The two sell exits can add the roll count or "Inventory Full." to the notification.

## Tips for Best Results

1. **Clear inventory space** before you start for longer runs
2. **Choose one redirect option** for a full inventory. The sell option stops at the menu.
3. **Set a roll limit** if you want a controlled session
4. **Use a stable network connection** for fewer interruptions
