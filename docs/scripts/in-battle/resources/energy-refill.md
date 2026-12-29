---
title: Apple Refill and AP Management
description: Select one AP refill resource, limit its use, or wait for natural AP regeneration.
tags:
    - battle
    - apples
    - refill
---

# Apple Refill and AP Management

Action Points (AP) let you start quests. When the game requests more AP, FGA can use a resource, wait, or stop.
The [Battle Launcher](../../../battle-setup/launcher.md) stores the selection and amounts for each game server.

> [!WARNING]
> Saint Quartz (SQ) is premium currency. **Hide SQ in AP Resources** disables the SQ button but keeps any previous selection.
> **Wait for AP Regeneration** also permits resource use before the last run.

## Wait without spending resources

1. Open **More Settings** in the launcher.
2. Disable **Hide SQ in AP Resources** so that you can inspect the full selection.
3. Open **Run Options**.
4. If a resource is active under **Refill**, select it again to clear the selection.
5. Check that the heading says **Refill: None**.
6. Enable **Wait for AP Regeneration**.
7. If necessary, enable **Hide SQ in AP Resources** again.

FGA closes the AP prompt and waits 60 seconds before it tries again.
To stop at the AP prompt instead, keep the selection empty and disable **Wait for AP Regeneration**.

## Limit resource use

1. Open **Run Options**.
2. Select one resource under **Refill**.
3. Set the maximum quantity that FGA can spend, from 0 to 9999.
4. Check the resource name and the quantity before you start.

Each button includes the saved quantity for that resource. Selecting another resource replaces the current selection.
Zero prevents further use of that resource.

| Button | Resource | AP per item |
| --- | --- | --- |
| **Copper** | Copper apple | 10 |
| **Blue** | Bronze apple | 40 |
| **Silver** | Silver apple | 50% of maximum AP |
| **Gold** | Gold apple | 100% of maximum AP |
| **SQ** | Saint Quartz | 100% of maximum AP |

## When does FGA wait?

| Condition at the AP prompt | Wait enabled | Wait disabled |
| --- | --- | --- |
| Last run with a run limit | Wait | Use the selected resource if the limit permits it. Otherwise stop. |
| Earlier run or no run limit, with a selection and a positive balance | Try the refill | Try the refill |
| No selection or no remaining balance | Wait | Stop with **AP Ran Out** |

For example, set a limit of three runs and select two gold apples.
With waiting enabled, FGA can spend apples on runs one and two. It waits if run three needs more AP.

## Over Recharge AP

This option applies to **Copper**, **Blue**, and **Silver**.
FGA reads the maximum quantity in the game dialog. If that quantity fits the remaining limit, FGA selects it.
Otherwise, FGA reads the minimum quantity. With **Over Recharge AP** off, FGA reads only the minimum.

If the minimum exceeds the remaining limit, FGA stops before it taps **OK**.
It also stops if it cannot read a required amount or find **OK**.
Gold apples and SQ use one item per refill.

## Check the refill count

FGA counts items. For example, a single refill with three apples counts as three.
When the script ends, FGA subtracts the amount from the saved count for that resource.
A normal manual stop also updates the count. A forced shutdown can interrupt this update.

If the dialog stays open after FGA taps **OK**, FGA stops and counts the attempted amount.
Check the game inventory before you change the remaining count.
See [Exit reasons and session statistics](../script-control/auto-battle-exit-reasons.md).
