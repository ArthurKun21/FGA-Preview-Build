---
title: Materials Selection
description: Choose which drops FGA counts and when to stop farming. Reuse material settings across battle configs.
tags:
    - battle
    - materials
    - farming
    - configuration
---

# Materials Selection

Farming stops when **Remaining** reaches zero for **any enabled material**, even if you still need other drops. Each material has its own target.

## Set a farming target

1. Open a battle config in the **Library**.
2. Under **Farming**, choose **Tap to edit materials**.
3. Tap a material in **Copper**, **Silver**, or **Gold** to add it to the config.
4. Tap the material again or use its pencil button to open the editor.
5. Under **Current battle config**, select **Enabled**.
6. Set **Remaining** to the number of drops you still need.
7. Set **Refill count** to the target for the next session.
8. Use the back arrow to close the editor.

Changes save automatically to this config. You can also adjust **Enabled** and **Remaining** in the [Battle Launcher](launcher.md) before starting. To change **Refill count**, use the material editor.

## Find and remove materials

When you open the screen, selected materials appear first in each tab. Newly added materials keep their place in the list so you can tap them again to edit. If the selection is empty, the instructions stay visible for the rest of this visit. Selected rows show **Remaining**, **Refill**, and **Disabled** if tracking is off.

The grid fits as many columns as the available width and text size allow. On wider screens, the editor can open beside the grid. On narrower screens, it takes the grid’s place.

- **Search** by name. Search ignores capitalization. The floating **Search** button keeps the query and moves the cursor to the field. Tap the clear icon in the field to clear the query.
- **Switch rarities** to see other results. If the current tab has no matches, choose an action such as **Show Silver matches** to keep the query and switch tabs. If nothing matches anywhere, choose **Clear search**.
- **Read the tab counts** separately. **Selected** includes disabled materials and selections hidden by the search. **Found** counts all search matches in that rarity.
- **Remove one material** with the × button on its row or **Remove from this config** in the editor.

> [!WARNING]
> **Clear all materials** clears every selection on every tab. This includes materials outside the search results.
> FGA keeps the shared defaults.

## How FGA uses the limits

Tap the number between **−** and **+** to type or paste a whole number. Choose **Apply**, press Enter, or tap **Done** on the keyboard. Values below 1 become 1 and values above 999 become 999. **Cancel** keeps the previous count. You can also tap **−** or **+** for a single step or hold either button to repeat.

When **Enabled** is off, FGA skips that material. You can still change its **Refill count**. **Enable and set both counts to 1** resets just this material in the current config.

FGA counts drops on the results screen. As soon as one enabled material meets or exceeds its target, farming stops. At script exit, FGA subtracts each enabled material’s drops from its own **Remaining** count. For every target reached, FGA disables that material and resets **Remaining** to its **Refill count**. Turn it back on to farm it again.

**Example:** You enable Evil Bone with 3 remaining and Proof of Hero with 5 remaining. After 3 bones and 2 proofs, Evil Bone reaches zero. FGA stops and reports **Farmed 5 materials** because the message counts all tracked drops. FGA disables Evil Bone and restores its refill count. Proof of Hero stays enabled with 3 remaining.

## Reuse settings with a shared default

When you add a material, FGA uses its shared default, including its **Enabled** state. Without a default, the material starts enabled with both counts set to 1.

Under **Shared default** in the editor:

- **Save as default** stores **Enabled**, **Remaining**, and **Refill count** for future additions to any battle config. **Overwrite default** replaces the saved values.
- **Load default** copies the saved values into the current config. This replaces the settings shown under **Current battle config**.
- `Delete default` removes the saved values. You need a saved default before you can load or remove it.

Changing a default leaves existing selections unchanged.
After you replace or remove a default, tap **Undo** in the message to restore the previous default.

## Undo, revert, or retry a change

- **Undo** reverses the last change to this config. This includes count edits, selection changes, and loading a default.
  Rapid edits to one count form one step. Use the message for changes to shared defaults.
- **Revert changes** restores the selections and settings from when you opened this screen. It keeps the search and current tab. Tap **Undo** to recover your edits. Earlier undo steps remain available.
- **Retry** is available for failed edits while Materials is open. You can close the editor and retry from the list. Leaving Materials waits for pending saves. If a save fails while you wait, retry it or go back again to leave without that change.
- If FGA cannot read the original settings, repeat the edit after checking the values. If you see **Materials changed. Kept the latest settings.**, another change took precedence. Check the latest values before trying again.

## Older battle configs

FGA converts the old shared limit into a separate **Remaining** count for each tracked material. The old default count becomes **Refill count**, and the old limit switch sets **Enabled** for each material. If the switch was off, enable the materials you want to track.

For example, an old shared limit of 5 stopped farming after 5 drops in total. After conversion, one enabled material must reach 5 drops to trigger a material stop.

## Troubleshooting

- **Drops are missing:** Check **Enabled** for the material. Check the quest drops and the visibility of the results screen.
- **Farming stops early:** Check **Remaining** for every enabled material across all three tabs. A selected material can be hidden by the current search.

## Related documentation

- [Battle Config](config.md)
- [Battle Launcher](launcher.md)
- [Materials and Drop Tracking](../scripts/in-battle/tracking/materials-tracking.md)
