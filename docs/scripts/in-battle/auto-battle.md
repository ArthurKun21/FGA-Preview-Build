---
title: Auto Battle
description: Prepare a battle config, start a quest, control a session, and review the results.
tags:
    - battle
    - farming
    - automation
search:
    boost: 2
---

# Auto Battle

Auto Battle repeats quests with the [battle config](../../battle-setup/config.md) you select.
A **run** is one quest. A **session** starts when you start the script and can include many runs.

## Test a config

1. Complete the [Android setup](../../app/requirements.md).
2. Open the [Library](../../app/library.md).
3. Create a config or select an existing config.
4. Check the server and the [party slot](script-control/party-selection.md).
5. Choose a [support mode](support/selection-modes.md).
6. Check the [active script](../../battle-setup/script-management.md) and [card rule](../../battle-setup/card-priority.md).
7. Open the quest screen in the game.
8. Tap the floating play button.
9. Select the config in the [Battle Launcher](../../battle-setup/launcher.md).
10. Under **Run Options**, enable **Remaining Runs** and set the count to 1.
11. Clear the [refill selection](resources/energy-refill.md#wait-without-spending-resources) for a test without spending items on AP.
12. Check the consumable switches in the game.
13. Select **Start**.

Watch the first run. Check the party, selected support, skill targets, and results before you increase the run count.

## What happens during a run?

| Phase | What FGA does |
| --- | --- |
| Quest selection | Selects the quest and checks for an AP request, a full inventory, or other prompts. |
| Support | Searches the support list or waits for you to select a support. |
| Party | Checks the party slot, boost items, and available consumable switches. |
| Turn | Tracks the wave and servants. Executes commands for the current turn. Selects cards. |
| Results | Checks bond levels, materials, CE drops, and rewards. Handles the friend request. |
| Repeat | Checks stop conditions and consumable counts before the next run. |

The starting screen determines which steps FGA needs. See [Screen detection](script-control/screen-detection.md).

### Support

- **First** selects the first available support.
- **Preferred** uses [your requirements](../../battle-setup/support.md). If the search fails, FGA tries the fallback mode.
- **Manual** lets you select a support. The [manual selection switch](support/selection-modes.md#manual-mode) controls whether you must resume the script.

### Turns and attacks

[Script Maker](../../battle-setup/script-maker.md) stores your commands by wave and turn.
An explicit enemy target takes priority over [Auto Target](skill-system/auto-target.md).
FGA executes [skills](skill-system/skill-execution.md) and uses the active card rule to fill the attack sequence.

Use [Card Simulation](card-selection/card-simulation.md) to test the rule without starting a quest.
For a battle that you want to play yourself, enable **Manual Battle Config** in **More Settings**.
FGA leaves skill and card selection to you. It can still handle quest setup and results.

## Choose when to stop

| Goal | Setting |
| --- | --- |
| Finish a number of quests | **Remaining Runs** |
| Collect Craft Essence (CE) drops | [Remaining CEs](tracking/ce-drops.md) |
| Collect materials | [Remaining](tracking/materials-tracking.md) for each material. FGA stops when **any** enabled material reaches its target. |
| Stop at a bond level, first clear, or CE reward | [Battle settings](../../app/global-battle.md) |
| Stop when a wave takes more turns than expected | **Off-script Exit** in [Script Exit](../../battle-setup/config.md#script-exit) |

The limits for [teapots](resources/teapots.md) and [Storm Pods](resources/storm-pods.md) control item use.
The quest can continue after either limit expires.

## Pause and resume

1. Select **Pause** to suspend the script.
2. Review the statistics and **Remaining Commands**.
3. To finish only the current run, enable **Stop after this run**.
4. Select **Resume**.

Use **Stop** to end the script immediately.
If FGA pauses for manual support, select the support in the game before you resume.
If your party loses the battle, the [withdrawal setting](script-control/withdraw.md) controls the next action.

## Review the session

Read the [reason for the stop](script-control/auto-battle-exit-reasons.md) and the session totals.
You can open the result again in [History](../../app/history.md).
For incorrect commands, check [wave detection](tracking/stage-tracking.md) and [servant tracking](tracking/servant-tracking.md).
