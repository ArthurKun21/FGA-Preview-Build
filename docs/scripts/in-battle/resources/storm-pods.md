---
title: Storm Pods
description: Set the limit for optional Storm Pod use. Check the switch and the number of uses after a quest.
tags:
    - battle
    - storm pods
    - Ordeal Call
---

# Storm Pods

The launcher limits optional Storm Pod use on quests that have a switch.
The limit cannot change a quest's entry requirements.
Farming can continue after the item limit expires.

## Set the limit

1. Open **Run Options** in the [Battle Launcher](../../../battle-setup/launcher.md).
2. Disable **Skip Consumables Check**.
3. Enable **Remaining Ordeal Call Pods**.
4. Set the remaining count from 1 to 9.
5. Set a separate run limit if you want to stop after a specific number of quests.

Set the default count from 1 to 9 in [Default Run Configuration](../../../battle-setup/config.md#default-run-configuration).
When the remaining count reaches zero, FGA disables the limit and restores the default count.

> [!WARNING]
> With **Skip Consumables Check** on, FGA ignores both the pod and teapot switches.
> The game can still use an item if its switch stays on.

## Check the switch

FGA checks the party popup for the pod switch.
On the repeat screen, it looks beside the [teapot](teapots.md) switch.
Some layouts have only a teapot switch.

When FGA detects an active switch, it counts each completed run once.
FGA switches pods off when the item limit expires, the run limit is complete, or you request **Stop after this run**.

**Example:** With two pods and one run, FGA counts one pod if the switch was on.
One pod remains in the config. FGA switches the item off on the repeat screen.

## Ordeal Call quests

An Ordeal Call quest can end without a repeat screen.
If FGA previously detected an active switch, it counts the use at quest end.
FGA cannot change the switch on that screen. Check it before the next quest.

## Check the result

The [session statistics](../script-control/auto-battle-exit-reasons.md) include the pod count only after FGA counts a use.
If the count is missing, check whether the quest has a pod switch and whether FGA checks consumables.
