---
title: Auto Target Enemy Selection
description: Set the enemy target by command or let FGA search for Danger and Servant markers.
tags:
    - battle
    - targeting
---

# Auto Target Enemy Selection

**Auto choose target** searches for a **Danger** or **Servant** marker.
FGA uses the marker and the enemy position. It does not compare enemy HP, charge, or attack strength.

## Enable automatic selection

1. Open the [battle config](../../../battle-setup/config.md#additional-settings).
2. Under **Additional Settings**, enable **Auto choose target**.
3. Check the commands for the turn in [Script Maker](../../../battle-setup/script-maker.md#set-enemy-targets).

An enemy target command in the current turn prevents automatic selection for that turn.
Use an explicit target when the attack must hit a specific enemy.

## Which enemy does FGA select?

FGA uses the last matching position in its list.
The list contains positions A to C for three enemies, then A to F for six enemies.
The two layouts use different markers.

For example, if A and C have markers in a three-enemy battle, FGA selects C.
Both marker types have the same priority. If the selected position stays the same, FGA skips the extra tap.
If FGA finds no marker, it leaves the target unchanged.

## Set a target for a raid

Auto Target does not search raid positions.

1. In Script Maker, open **Enemy Formation**.
2. Select **Raid** for three minions or **Raid v2** for six minions.
3. Select the boss or a minion before the skill or attack.

Script Maker records `t[RaidBoss-L3]` or `t[RaidBoss-L4]` for the boss.
See the [target table](../../../battle-setup/script-maker.md#set-enemy-targets) for the other codes.

If the target is wrong, check the formation and any explicit target first.
Then check the [game area](../../../app/advanced.md#select-the-game-area-mode) and the marker images.
