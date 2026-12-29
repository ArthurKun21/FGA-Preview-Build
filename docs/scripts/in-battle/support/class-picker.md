---
title: Support Class Selection
description: Select the first support tab to search. Add a search on the All tab before a refresh.
tags:
    - battle
    - support
    - classes
---

# Support Class Selection

**Support Class** controls which list FGA opens in the game.
The [selection mode](selection-modes.md) determines which entry FGA chooses.

## Select a class

1. Open a [battle config](../../../battle-setup/config.md).
2. Select **Support**.
3. Under **Support Class**, select the icon for the tab you want.
4. To clear the choice, select the same icon again.

| Choice | Where FGA searches |
| --- | --- |
| No icon selected | The current tab in the game |
| **All** | The All tab |
| **Saber**, **Archer**, **Lancer**, **Rider**, **Caster**, **Assassin**, or **Berserker** | The selected class tab |
| **Extra** | The Extra tab, which includes classes such as Ruler and Avenger |
| **Mix** | The mixed support tab |

The picker has no separate **None** icon. A cleared selection keeps the current game tab.
Selecting **All** explicitly opens the All tab.

## Also check the All class

Enable **Also check the All class** to search **All** after the selected class.
The option requires a specific class, including **Extra**.
It is unavailable with **All**, **Mix**, or an empty selection.

For example, you need a particular Caster:

1. Select **Caster**.
2. Enable **Also check the All class**.
3. Set the [preferred servant](preferred-servant.md).
4. Set the [swipe and refresh limits](refresh.md).

FGA searches **Caster** first. If that search fails, FGA searches **All** with a new swipe count.
After a refresh, FGA returns to **Caster**.
If the search still fails, FGA tries the fallback mode.

## Class filters in Atlas

When you add a servant, the [Atlas selector](../../../app/atlas.md#filter-the-list) starts with the chosen class filter.
**Extra** includes all extra class groups. **All**, **Mix**, and an empty selection leave the class filter open.
Change **Display options** to find a servant in another class.

If FGA opens the wrong tab, check the class icon, the active game server, and the support layout.
See [Preferred Support](../../../battle-setup/support.md#support-class-selection).
