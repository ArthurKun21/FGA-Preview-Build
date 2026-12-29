---
title: Coordinate Overrides
description: Change where a script taps or searches for an image. Preview the result for each server and screen layout.
tags:
    - settings
    - coordinates
    - troubleshooting
---

# Coordinate Overrides

A coordinate tells FGA where to tap, where to search, or how large an area to use.
Use an override when one control moves in the game.

- If all taps miss their targets, check the [game area](advanced.md#select-the-game-area-mode) first.
- If the control stays in place but its image changes, check [Template Overrides](template-overrides.md).

## Find a coordinate

1. Open **Settings → Fine-tune → Coordinate Overrides**.
2. Select **All** for the complete list or **Overridden** for coordinates with saved overrides.
3. Enter part of the name or key in **Search by name or key**.
4. Select a coordinate.
5. In **Coordinate preview**, select a server.
6. Select the screen layout.

The preview identifies the value that the script would use. It also identifies the source: **Built-in** or **Override**.
The preview controls do not change the game server or the layout of the game.

## Add or edit an override

1. Select **Add** for a built-in value or **Edit** for an existing override.
2. Under **Apply to servers**, select one or more servers. Select **Shared** for a common value.
3. Under **Screen layout**, select **Normal**, **Wide**, **Ultra wide**, or **Default**.
4. Enter the values for the coordinate type.
5. Check the server and layout. **Add** copies the source row, which can differ from the preview.
6. Select **Apply**.
7. Check the result in **Coordinate preview**.
8. Start a new script to use the change.

| Type | Values |
| --- | --- |
| **Point** | X and Y specify a position. |
| **Region** | X and Y specify the top left corner. Width and height specify the search area. |
| **Size** | Width and height specify the dimensions. |

Use whole numbers in script units. FGA scales these units to the game area.
Width and height must be greater than zero.

Choose the reference point for each axis:

- Measure X from the left edge, center, or right edge. Positive values move right. Negative values move left.
- Measure Y from the top or bottom edge. Positive values move down. Negative values move up.

For example, to place a point 40 units from the right edge, select **Right**. Enter `-40` for X.

> [!WARNING]
> A change to the server or layout moves the override to the new selection.
> To keep the existing override, add a separate override.

## Which value does FGA use?

FGA checks the selected server first. Better FGO uses its base server.
If FGA finds no applicable value, it repeats the search under **Shared**.

| Game layout | Search order within each server |
| --- | --- |
| Normal | Normal, then Default |
| Wide | Wide, then Default |
| Ultra wide | Ultra wide, then Wide, then Default |

For example, a server's **Default** value takes priority over **Shared → Wide** on a wide screen.

> [!WARNING]
> A **Default** override replaces all built-in layouts for that coordinate on the selected servers.
> **Shared** with **Default** replaces all built-in values for that coordinate on all servers.
> FGA still uses other applicable overrides.

## Delete an override

1. Open the coordinate under **Overridden**.
2. Select **Delete** for the override.
3. Compare **Before** with **After deletion** for the affected servers and layouts.
4. Select **Delete** to continue.

Another override can still apply after deletion. Check the preview before the next run.
To leave the editor without saving a draft, use **Back** and select **Discard changes**.

## Troubleshooting

| Problem | Action |
| --- | --- |
| **Apply** is unavailable | Check for blank fields, invalid numbers, or an unchanged value. Select a server or **Shared**. |
| Two overrides cover the same server and layout | Edit the existing override or select a different target. |
| The saved values changed | Select **Refresh**. Compare the saved values with the draft. Choose whether to edit the saved override or keep a new draft. |
| FGA cannot read `override_coordinates.json` | Check file access, the file format, and duplicate targets. The size limit is 1 MiB. Retry the operation. |
| FGA cannot save | Check free space and write access. Retry the operation. |
| The script still uses the previous value | Check the server and layout in the preview. Start a new script. |
