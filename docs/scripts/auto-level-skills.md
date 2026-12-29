---
title: Auto Level Skills
description: Select a target level for each servant skill. Check the detected levels and read the results after enhancement.
tags:
    - scripts
    - enhancement
    - skills
search:
    boost: 2
---

# Auto Level Skills

This script upgrades up to three active skills for one servant.
For passive append skills, use [Auto Level Append](auto-level-append.md).

> [!WARNING]
> Upgrades consume materials and QP. Check each starting level against the game before you start.

## Select target levels

1. Open **Skill Enhancement** in the game.
2. Select a servant.
3. Tap the floating play button.
4. Check the starting level for **Skill 1**, **Skill 2**, and **Skill 3**.
5. Select the skills that you want to upgrade.
6. Set the target level for each selected skill, up to level 10.
7. Review **Level up by** for each skill.
8. Select **Start**.

![Selected servant and current skill levels](../assets/scripts/Level-Skill.png)

![Skill enhancement controls](../assets/scripts/Level-Skill-Dialog.png)

The target level and the upgrade count are different.
For example, to increase a skill from level 4 to level 6, select 6. The launcher indicates **Level up by 2**.
**Reset** returns that skill's target to the starting level. Clear the selection to skip the skill.

## Unavailable skills

FGA reads the level numbers on the game screen. It can mark skill 2 or 3 unavailable if it cannot read the number.
Skill 1 can default to level 1 after a failed reading. FGA disables the controls for unavailable skills and skills at level 10.

![Game screen with unavailable skill slots](../assets/scripts/Level-Skill-Limited.png)

![Launcher with unavailable skill slots](../assets/scripts/Level-Skill-Limited-Dialog.png)

If the levels differ from the game, cancel the setup. Check that no overlay covers the numbers.
Open the launcher again after the screen stops moving.

## Read the results

FGA processes the selected skills in numerical order. It checks the current level during each upgrade.
The summary includes the starting level, target, progress, and result for each skill.

| Result | Meaning |
| --- | --- |
| Target level met | The skill reached the target. |
| No upgrade | The target equals the starting level. |
| Insufficient materials | FGA stops work on that skill. It can continue with another selected skill. |
| Insufficient QP | FGA stops the script. Later selected skills indicate an early stop. |
| No servant | Select a servant before you open the launcher. |
| Manual stop or unexpected error | Check the current levels in the game before you retry. |

FGA clears the skill selections and upgrade counts when the script ends.
Use [History](../app/history.md) to review the results later.
