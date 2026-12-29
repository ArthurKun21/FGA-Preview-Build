---
title: Support Image Maker
description: Capture images of support servants, Craft Essences, and friend names from the game. Save selected images to the gallery.
tags:
    - scripts
    - support
    - images
search:
    boost: 2
---

# Support Image Maker

Use Support Image Maker to capture friend names or save specific servant and Craft Essence (CE) images.
You can also select servants and CEs from [Atlas](../app/atlas.md) without capturing an image.

## Capture the images

1. Open the support selection screen or the friend list in the game.
2. Scroll until the complete entries you need are visible.
3. Tap the floating play button.
4. Select **Support Image Maker** in the launcher.

FGA reads up to two complete entries from one screenshot. It extracts the servant portrait, CE, and friend name.
For a Grand servant, FGA uses the Grand layout and captures the CE in slot 1.
If FGA finds no complete entry, adjust the list position and try again.

## Save selected images

1. Review the images under **Support Image Maker**.
2. Select the images you want to keep.
3. For each servant, enter a folder name and a separate file name for the appearance.
4. For each CE and friend, enter a file name.
5. Correct any name errors.
6. Select **Save**.
7. Open the [Support Gallery](../app/support-gallery.md) to check the saved entries.

For example, use `Waver` as the servant folder and `asc3` as the file name.
Use a different file name for another ascension or costume.

## If you cannot save

- Select at least one image.
- Complete all name fields for the selected images.
- Use file names without a leading period or path separators.
- Give each selected image of the same type a different path. Capitalization alone does not distinguish two names.
- If the save fails, check the error and [storage access](../app/storage.md).
  FGA clears each successful selection. Retry the remaining images.

Save the images before you start another capture. Each capture clears the temporary folder.
This utility does not create a record in [History](../app/history.md).

To use the images in a config, see [Preferred Support](../battle-setup/support.md).
