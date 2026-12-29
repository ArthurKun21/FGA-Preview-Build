---
title: Exit Reasons and Session Statistics
description: Find the cause of a pause or stop. Read battle results and check the remaining limits before the next session.
tags:
    - battle
    - exit
    - statistics
    - troubleshooting
---

# Exit Reasons and Session Statistics

If FGA pauses, you can resume the same session. If the script ends, review the result before you start a new session.
Open [History](../../../app/history.md) to read a previous result.

## Pauses and the pause screen

Select **Pause** to inspect the current run. **Remaining Commands** lists the commands that FGA has yet to execute.
After a completed run, FGA can estimate the time left if you set a run limit.

- To continue, select **Resume**.
- To end the session after this quest, enable **Stop after this run**. Select **Resume**.
- To end the session immediately, select **Stop**.

In [Manual support mode](../support/selection-modes.md#manual-mode), **Exit on Manual Support Selection** controls the pause.
With the switch off, FGA waits for your selection and checks the next screen automatically.
With the switch on, select a support in the game. Then select **Resume**.

## Limits and rewards

| Reason | What happened |
| --- | --- |
| Run limit | FGA counted the requested runs. A quest that cannot repeat can also end with a run count. |
| CE limit | FGA counted enough Craft Essence drops on the results screen. |
| Materials farmed | At least one enabled material reached its target. The message gives the total of all tracked drops. |
| CE GET | FGA detected CE reward details with **Stop on CE GET** on. See [CE drops](../tracking/ce-drops.md#stop-on-ce-get). |
| First-clear rewards | FGA detected the quest reward screen with the first-clear stop option on. |
| Bond level | FGA read a bond level at or above the target. |
| Stop after this run | FGA reached the end of the run after your request. |

## Problems that stop a run

| Reason | What to do |
| --- | --- |
| AP ran out | Check the selected resource and remaining quantity. The minimum refill can exceed the amount left. See [AP management](../resources/energy-refill.md). |
| Inventory full | Make space in the inventory that the game identifies. |
| No Command Spells | Check available spells and the [spell commands](../skill-system/skill-execution.md#command-spells). |
| No preferred support | Enable a preferred servant or select a default CE. Friend names alone do not start the search. |
| Missing support image | Check the [gallery](../../../app/support-gallery.md), storage access, or [Atlas data](../../../app/atlas.md) for the named entry. |
| Skill command error | Check the active script in [Script Maker](../../../battle-setup/script-maker.md). Review the indicated command. |
| Card priority error | Check the active [card rule](../../../battle-setup/card-priority.md) and its order for the affected turn. |
| Withdrawal disabled | The game offers withdrawal. Choose how to continue in the game. See [Withdrawal](withdraw.md). |
| Preset quest | Check for a fixed party or a missing [party indicator](party-selection.md). |
| Duplicate CE | The JP game reported a duplicate Craft Essence. Check the party equipment. |
| Daily reset | Complete the login procedure in the game. Start a new session. |
| Out of Commands | The script exhausted its command turns. Check the start point, skipped turns, and exit settings. |
| Off-script | The current wave needs a turn outside the script. Add a turn or review **Off-script Exit**. |
| User stop | You stopped the script. Review the saved limits before you restart. |
| Unexpected error | Note the screen and the error. Use [Advanced Settings](../../../app/advanced.md) to share the logs. |

## Read the summary

- **Duration** excludes pauses. The run count includes completed quests.
- For one completed run, FGA gives the turn count. For several runs, it gives average time and turn statistics.
- The refill count measures items. A single refill can use several apples.
- The withdrawal count appears after a withdrawal.
- The rewards section lists counted drops. If the CE limit ends the session, the reason includes the CE count.
- The [teapot](../resources/teapots.md) and [Storm Pod](../resources/storm-pods.md) totals reflect detected uses.
- Support picks can include servants, CEs, and friends. Expand each available group to review the matches.

## Check the next run

When a session ends, FGA subtracts completed runs, CE drops, materials, and refill items from the applicable counts.
Completed run, CE, and material targets become inactive and return to their default counts.
Refill counts stay at zero until you increase them.

After at least one completed run, FGA updates **Records** in the [battle config](../../../battle-setup/config.md#records).
It adds the completed runs to **Usage Count** and the session duration to **Total Usage Time**.
It also resets the script start point.
