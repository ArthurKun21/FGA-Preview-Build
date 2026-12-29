---
title: Teapots
description: Control the Stargazer’s Teapot switch, limit the number of uses, and check the session total.
tags:
    - battle
    - teapots
    - bond
---

# Teapots

A Stargazer’s Teapot doubles the bond points for a quest that supports this item.
The teapot limit controls item use. Farming can continue after the last teapot.

## Set the limit

1. Open **Run Options** in the [Battle Launcher](../../../battle-setup/launcher.md).
2. Disable **Skip Consumables Check**.
3. Enable **Remaining Teapots**.
4. Enter the number of teapots to use, from 1 to 999.
5. Set a separate run limit if you want FGA to stop after a specific number of quests.

Set the default count from 1 to 300 in [Default Run Configuration](../../../battle-setup/config.md#default-run-configuration).
When the count reaches zero, FGA disables teapot use in the config and restores the default count.
Enable the option again to use that count.

> [!WARNING]
> **Skip Consumables Check** leaves the game switches unchanged.
> If a switch is already on, the game can continue to use the item.

## How FGA counts teapots

FGA looks for the teapot switch in the party popup. If the popup is absent, it checks the party screen directly.
On the repeat screen, FGA checks both possible switch positions.

FGA counts a completed run once when it detects the active switch.
It switches the item off when the limit expires, the run limit is complete, or you request **Stop after this run**.
If it cannot find the switch, it cannot change it.

**Example:** Set two runs and one teapot. FGA uses the teapot for the first run.
On the repeat screen, it counts the item and switches it off for the second run.

## Ordeal Call quests

Some quests end without a repeat screen. FGA uses the last known switch state to count the item at quest end.
It cannot switch the item off on that screen. Check the switch before the next quest.

## Check the result

Review the teapot count in the [session statistics](../script-control/auto-battle-exit-reasons.md).
If the count stays at zero, check the quest, the switch, and **Skip Consumables Check**.
For the other item in the popup, see [Storm Pods](storm-pods.md).
