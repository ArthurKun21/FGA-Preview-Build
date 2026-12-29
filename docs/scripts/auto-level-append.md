---
title: Auto Level Append
description: Unlock append skills with Servant Coins and set the number of upgrades for each of the five skills.
tags:
    - scripts
    - enhancement
    - append skills
    - servant coins
search:
    boost: 2
---

# Auto Level Append

FGA supports **Append 1** through **Append 5** on all servers.
It detects the locks on the enhancement screen. It cannot read the current append skill levels.

> [!WARNING]
> Unlocking a skill spends Servant Coins. Upgrades spend materials and QP.
> Check the servant and each skill level before you start.

## Set the number of upgrades

1. Open the append skill enhancement screen in the game.
2. Select the servant.
3. Tap the floating play button.
4. Check the lock status for each skill.
5. For a locked skill that you want to use, select **Check(✓) to unlock**.
6. Set **Level up by** to the number of upgrades, from 0 to 9.
7. Check all five rows.
8. Select **Start**.

![Five append skills on the enhancement screen](../assets/scripts/Level-Append-Extended.png)

| Goal | Unlock option | Level up by |
| --- | --- | ---: |
| Skip a locked skill | Off | 0 |
| Unlock a skill without an upgrade | On | 0 |
| Unlock a skill and reach level 6 | On | 5 |
| Increase an unlocked skill from level 6 to level 10 | Unavailable | 4 |
| Skip an unlocked skill | Unavailable | 0 |

Use **Reset** to return an upgrade count to zero. Check the unlock option separately.
If the upgrade control is unavailable, check whether the skill needs an unlock first.

![Example of the append skill controls](../assets/scripts/Level-Append-Extended-Dialog.png)

## Read the results

FGA processes the skills in numerical order.
It skips a skill if you request neither an unlock nor an upgrade.
After an unlock, FGA attempts the requested number of upgrades.
The summary lists the requested changes, completed upgrades, and result for each skill.

| Result | Action |
| --- | --- |
| No servant | Select a servant before you open the launcher. |
| Unable to unlock | Check the lock and the number of Servant Coins in the game. |
| Insufficient materials | Check the items for that skill. FGA can continue with the next skill. |
| Insufficient QP | FGA stops the remaining upgrades. Check which skills still need upgrades. |
| Unable to upgrade further | Check the current level and the available resources. |
| Delay, manual stop, or unexpected error | Check the actual levels in the game before you repeat the operation. |

Completion means that FGA processed the list. Check each result before you assume all upgrades succeeded.
FGA clears the unlock requests and upgrade counts when the script ends.
Review past results in [History](../app/history.md).

For active skills, see [Auto Level Skills](auto-level-skills.md).
