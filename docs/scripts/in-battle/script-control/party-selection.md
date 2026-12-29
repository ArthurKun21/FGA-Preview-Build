---
title: Party Selection and Team Setup
description: Choose an in-game party slot or keep the current party. Check how FGA handles a preset quest.
tags:
    - battle
    - party
    - team
---

# Party Selection and Team Setup

The **Party slot** setting selects a party that already exists in the game.
[Teams](../../../battle-setup/teams.md) supplies servant and Mystic Code information to the script editor.
FGA does not build the party in the game.

## Select a party

1. Prepare the party in the game.
2. Open the [battle config](../../../battle-setup/config.md) in the Library.
3. Under **Farming**, select **Party slot**.
4. Select **Current party** or a slot from **1** to **15**.
5. Select **Done** to apply the choice. Select **Cancel** to keep the previous value.

All servers have 15 slot choices. **Current party** leaves the selection in the game unchanged.

## How FGA switches parties

For a numbered slot, FGA searches for the active party indicator above the party names.

| What FGA detects | Action |
| --- | --- |
| The requested slot is active | FGA keeps the party. |
| Another slot is active | FGA taps the requested slot. |
| No indicator | If selection proceeds, FGA taps a different slot first. It then taps the requested slot. |

The temporary switch avoids a problem with the **Start Quest** button after a second tap on the active slot.
FGA selects the party once per session. The game normally keeps it for subsequent runs.

## Preset quests

**Exit on Preset Quest** is a server setting in [More Settings](../../../battle-setup/launcher.md#more-settings-tab).
When this option is on, a missing party indicator can stop the script with **Preset Quest**.
If the game requires a specific party, check that party before you continue.

If FGA selects the wrong party, check the slot number, the server, and the [game area](../../../app/advanced.md#select-the-game-area-mode).
Check the [support settings](../support/selection-modes.md) separately.
