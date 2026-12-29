---
title: Auto Lottery
description: Automatically spin event lottery boxes in Fate/Grand Order using FGA Preview. Handle a full present box during events and collect rewards with the Gift Box script.
tags:
  - scripts
  - lottery
  - events
  - automation
  - farming
search:
  boost: 2
---

# Auto Lottery

The Auto Lottery script spins lottery boxes during Fate/Grand Order events and collects the rewards.

## Overview

The script spins the lottery box until the game shows the box as finished. When the present box becomes full, the script collects embers or opens the sell menu. The [Auto Gift Box](gift-box.md) script does the ember collection.

## How to Start

1. Check your event currency.
2. Open the **Event Lottery** screen in the game.
3. Tap the floating play button.
4. Choose the gesture and the action for a full present box.
5. Select **Start**.

FGA looks for the lottery cost on JP and NA. On other servers it checks for the finished box indicator.

## Workflow

```mermaid
flowchart TD
    A[Start Lottery Script] --> B[Apply Spin Settings<br/>Gesture, click count, long press duration]
    B --> C[Main Loop]
    C --> D[Check Screen State]
    D --> E{State?}
    E -->|Connection Dialog| R[Click Retry]
    E -->|Screen Transition| T[Click to Continue]
    E -->|Present Box Full| F[Handle Full Present Box]
    E -->|Lottery Done| G[Spin Again and Recheck]
    E -->|No Match| S[Spin the Lottery]
    R --> C
    T --> C
    G -->|Still Done| I[Exit:<br/>Out of Currency]
    G -->|Not Done| C
    F --> H{Collect embers?}
    H -->|Yes| J[Run Gift Box]
    H -->|No| K[Stop]
    J -->|Return to lottery| C
    J -->|Collection ends without return| K
    S --> C
```

## Key Features

### Spin Gestures

You select the gesture that presses the **Spin** button.

| Option | Behavior |
| --- | --- |
| **Multi-Click** | Taps the spin button several times. |
| **Long Press** | Presses and holds the spin button. |
| **Mixed Multi-Click and Long Press** | Alternates two multi-click spins with one long press. |

> [!NOTE]
> All servers have the same gesture options. FGA stores your choice for each game server.

### Present Box Full Handling

Enable **Receive embers** to collect items from a full present box. Otherwise, FGA stops.
FGA can return to the lottery after collection. If the game reports a full inventory during collection, FGA records that state.
At the next full box, it stops or opens the sell menu. You choose what to sell.

### Lottery Completion Detection

The script double-checks when the lottery box looks finished:

1. The script spins again.
2. The script checks whether the finished indicator disappears.
3. If the indicator stays visible, the script stops with the Out of Currency notification.

### Connection Errors

The game sometimes shows a connection dialog. The script clicks **Retry** and waits for the game to load.

## Settings

FGA stores these settings for each game server. Enable **Receive embers** to access the [Gift Box settings](gift-box.md#settings).

| Setting | Description |
| --- | --- |
| Lottery Gesture | The gesture that presses the Spin button. The default is Multi-Click. |
| Receive embers | Collect embers when the present box is full. |
| Experimental: Return to lottery | Return to the lottery after collection. |
| Experimental: Move to sell after gift box | Open the sell menu if collection reports a full inventory and the box fills again. Requires the return option. |
| Items to collect | Select one or more ember types. |
| Max Gold ember set size | Skip larger stacks of any selected type. The default is 1. |
| Max Gold ember total count | Limit the combined number of 4-star and 5-star gold embers. The default is 100. |

![Lottery](../assets/other-scripts/lottery.png)

![Lottery Dialog](../assets/scripts/Lottery.png)

## Spin Configuration

These two settings are global. They apply to all game servers. You can set them in the Fine Tune settings screen or in the lottery setup screen. The setup screen shows the sliders for the selected gesture.

| Setting | Range | Used By | Description |
| --- | --- | --- | --- |
| Lotto Clicks | 10 to 20, default 20 | Multi-Click, Mixed | Number of taps in one multi-click spin. |
| Lotto Long Press (in sec) | 10 to 30 seconds, default 10 | Long Press, Mixed | Hold time for one long press spin. |

> [!WARNING]
> A high click count can delay the stop request. Your phone may not accept presses while the taps run.

## Exit Reasons

The script stops and shows a notification when one of these conditions occurs:

| Exit Reason | Description |
| --- | --- |
| **Ran Out of Currency** | The finished indicator stays visible after the script spins and checks again. |
| **Present Box Full** | The present box is full and **Receive embers** is off. |
| **No Embers Found** | The gift box contains no embers to collect. |
| **Cannot Select Any More** | Collection finished with the return option off. The result includes the stack and gold ember totals. |
| **Present Box Full and Cannot Select Anymore** | The present box filled again during the collection and Move to Sell is off. The notification shows the picked totals. |
| **Reached Sell Banner** | The script reached the sell menu and stopped there. |
| **Sell Menu Not Found** | The script did not find the sell menu screen after the move to sell. |
| **Aborted** | You stopped the script. |

![Lottery Full](../assets/other-scripts/lottery-full.png)

## Tips for Best Results

1. **Clear your present box before you start.** This gives you longer runs without interruptions.
2. **Set ember collection limits.** This avoids unnecessary inventory management.
3. **Show embers at the start of the gift box list.** The collection needs visible embers to start.
4. **Keep the click count near the default.** A high count can delay the stop request.

## Present Box Full Flow

```mermaid
flowchart TD
    A[Present Box Full] --> B{Receive Embers<br/>enabled?}
    B -->|No| C[Exit:<br/>Present Box Full]
    B -->|Yes| D[Open the Gift Box]
    D --> E{Embers visible?}
    E -->|No| X[Exit:<br/>No Embers Found]
    E -->|Yes| F[Collect Embers]
    F --> G{Return to lottery<br/>enabled?}
    G -->|No| H[Exit with the<br/>picked totals]
    G -->|Yes| I[Return to the lottery and spin]
    I --> J{Next full box: was inventory<br/>full during collection?}
    J -->|No| D
    J -->|Yes| L{Move to Sell<br/>enabled?}
    L -->|Yes| M[Receive One Batch and<br/>Open the Sell Menu]
    L -->|No| N[Exit:<br/>Present Box Full and<br/>Cannot Select Anymore]
```
