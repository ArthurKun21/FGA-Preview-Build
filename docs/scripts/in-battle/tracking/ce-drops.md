---
title: CE Drops
description: Count Craft Essence drops on the results screen or stop when the game opens a Craft Essence reward.
tags:
    - battle
    - tracking
    - CE
---

# CE Drops

FGA has two ways to stop for a Craft Essence (CE).

| Goal | Setting | Screen that FGA checks |
| --- | --- | --- |
| Collect a number of CE drops | **Remaining CEs** in the [Battle Launcher](../../../battle-setup/launcher.md) | Quest drops |
| Inspect a CE reward | [Stop on CE GET](#stop-on-ce-get) in **Settings → Battle** | CE reward details |

## Set a drop target

1. Select the battle config in the launcher.
2. Open **Run Options**.
3. Enable **Remaining CEs**.
4. Enter the number of drops you still need, from 1 to 999.
5. Set a separate run limit if you want to limit the number of attempts.

Set **Default CEs** in [Default Run Configuration](../../../battle-setup/config.md#default-run-configuration) to change the count for the next target.

## How FGA counts drops

FGA searches the results screen for CE icons. For each icon, it checks the area above it for stars.
It counts the drop only when both images match. This count includes all matching CE drops.
It does not identify a particular CE by name.

If a slow transition leaves the results on screen, FGA can repeat the navigation tap without counting the drops again.

- Below the limit, or with the limit off, FGA sends a notification when it finds CE drops.
- At or above the limit, FGA counts the current run and stops. The stop message includes the CE count.
- FGA checks CEs before [materials](materials-tracking.md). A CE stop can prevent the material count and screenshot for that run.

## Check the remaining count

When the script ends, FGA subtracts the session total from **Remaining CEs** if the limit is on.
For example, if you start with 10 and collect 3, the next session starts with 7.
At zero or below, FGA disables the limit and restores **Default CEs**. Enable the limit again to use that count.

## Stop on CE GET

Enable **Settings → Battle → Stop on CE GET** to stop at the CE reward details.
These details can appear for first-clear or bond rewards. FGA skips this check for a Command Code reward.
With the option off, FGA sends a notification and closes the CE details.

## Troubleshooting

- **A drop is missing:** Check that FGA can see the icon and the stars above it.
- **No notification:** Check notification access. A drop that reaches the limit triggers the stop message.
- **FGA continues after a drop:** Check **Remaining CEs** in the active config. A normal drop may never open the reward details.
- **The total differs from your inventory:** Review the [session result](../script-control/auto-battle-exit-reasons.md) and drop screenshots.
