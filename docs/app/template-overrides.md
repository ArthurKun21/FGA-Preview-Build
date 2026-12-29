---
title: Template Overrides
description: Select a different server image for one game control. Compare the images and restore the default when necessary.
tags:
    - settings
    - template-override
    - images
---

# Template Overrides

FGA compares a screenshot with a reference image called a *template*.
If a game update changes a button, another server may already have the correct template.
You can use that image for one server without changing the other servers.

If the button moved, see [Coordinate Overrides](coordinate-overrides.md).

## Find a template

1. Open **Settings → Fine-tune → Template Overrides**. You can also use the **Fine-tune** section on **Home**.
2. Enter part of the template name in **Search**.
3. To limit the results, open **Filters**.
4. Select a script or **Any**.
5. Select a template to compare the images for NA, JP, CN, TW, and KR.

Search accepts the name on the screen or the internal template name.
It ignores case and accents. A close spelling can also match.
The script filter and search apply together. Clear the search or select **Any** if a template is missing.

FGA puts templates with overrides first. Each row includes a preview and the applicable scripts.
The preview in the list is a sample. Use the server rows in the detail screen to check the actual images.

You can change a template only if FGA has images for at least two servers.
The list also includes a separate section for templates that all servers share. You cannot edit these rows.

## Change the source image

1. Select the row for the server where you play. This is the target server.
2. On **Select Source Server**, check the target and its current image.
3. Select a source server whose image matches the game.
4. Check the image marked **Pending**.
5. Select **Apply** with the source server name.
6. Check the new image in the target row.
7. Start a new script to test the change.

The source list contains only other servers that supply an image for this template.
**Current** identifies a saved override. **Default** can identify the NA image when the target has no image of its own.
**Apply** becomes available when the selection differs from the saved override.

For example, select the **NA** row and use the **JP** image if it matches the new NA button.
This change also applies to **NA (Better FGO)**. It leaves the JP setting unchanged.

## Restore the default

1. Open the template.
2. Find the target server.
3. Select **Reset to default** on that row.
4. Start a new script.

FGA uses the target server's own image when available. Otherwise, FGA can use the NA image.
Saved overrides persist when you close the app. A running script keeps the images it loaded at startup.

## Troubleshooting

| Problem | Action |
| --- | --- |
| The list is empty | Clear **Search**. Set the script filter to **Any**. |
| The source server is missing | Check the target. You cannot select the target as its own source. The source must supply an image. |
| The match still fails | Compare the button with the preview. Check the [game area](advanced.md#select-the-game-area-mode) and the search region. |
| A later update changes the button again | Restore the default. Compare the current images before you choose another source. |

See also [Screen detection](../scripts/in-battle/script-control/screen-detection.md) and [Support Gallery](support-gallery.md).
