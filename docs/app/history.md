---
title: History
description: Find a previous script run, read its results, filter the list, or delete run records.
tags:
    - history
    - scripts
    - troubleshooting
---

# History

Open **History** to review past runs. FGA puts the most recent run first.
The list includes runs that you stopped and runs that ended with an error.
FGA groups runs by their start date in the device time zone.
Runs from the last week have daily headings. Earlier runs appear under **Older**.

> [!WARNING]
> If your previous preview stored run history in the database, save the details you need before the upgrade.
> The upgrade deletes those records. FGA stores new records in `script_runs.pb`.

## Read a result

1. Select a run.
2. Check the script, server, start time, end time, duration, and reason for the stop.
3. For a battle, review the [battle statistics](../scripts/in-battle/script-control/auto-battle-exit-reasons.md).

The skill and append skill scripts also show results for each skill.
Other scripts show the session details and the reason for the stop.
The duration excludes time that the script spent on pause.

FGA records the script that you started. For example, a lottery run can include gift collection.
**Support Image Maker** and **Play Button Detection** do not create history records.

## Filter the list

1. Open **Filters**.
2. Under **Server**, select one server or **Any**.
3. Under **Script**, select one or more scripts.
4. Close **Filters** to review the results.

FGA shows runs for the selected server that match any selected script.
The list has separate entries for the Better FGO servers.
Select **Any** to clear one filter. Use **Reset** to clear both filters.

## Delete records

> [!WARNING]
> You cannot restore deleted records. Check the scope in the dialog before you select **Delete**.

| Records to delete | Action |
| --- | --- |
| One run | Open its details. Select **Delete**. |
| Several runs | Press and hold a run. Select the other runs. Select **Delete**. |
| All runs that match the filters | Set the filters. Select **Delete filtered history**. |
| All runs | Clear the filters. Select **Delete all history**. |

In selection mode, **Select All** selects the runs in the list.
**Select Inverse** reverses the selection for each run in the list.
Cancel the dialog to keep the records.

## Troubleshooting

- **No runs match the selected filters:** Reset both filters.
- **Run not found:** Return to the list. The run may no longer exist.
- **Could not read script history:** Select **Retry**.
- **Could not delete the runs:** Check the selection before you retry.

For the commands in a script, see [Action history](../battle-setup/script-maker.md#action-history-delete-and-clear-all).
