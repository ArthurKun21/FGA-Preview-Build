---
title: Support Gallery
description: Find and manage stored images of servants, Craft Essences, and friend names. Use these images in Preferred Support.
tags:
    - support
    - images
    - gallery
---

# Support Gallery

The gallery contains the support images on your device. An entry can contain several images.
Use [Support Image Maker](../scripts/support-image-maker.md) to capture an image from the game.
You can also select servants and Craft Essences (CEs) directly from [Atlas](atlas.md).
Friend names require stored images.

## Find an image

1. Open the servant or CE list in **Atlas**.
2. Select **Open support images**.
3. Enter part of the entry name in the search field.
4. Select the entry to inspect its images.

For friend names, open **Support → Friend**. The gallery has no Mystic Code category.

## Manage an entry

| Action | Result |
| --- | --- |
| Enable **Favorite** | FGA lists favorites before other entries. |
| Select **Rename** | You can change a friend name and its file name. Servants and CEs keep their names. |
| Select **Delete** beside an image | A dialog asks you to approve the deletion of that image. |

> [!WARNING]
> Deletion affects the image file on your device. FGA deletes the gallery entry when you delete its last image.
> Check each battle config that uses the image.

## Use an image in a battle config

1. Open the config in the [Library](library.md).
2. Open [Preferred Support](../battle-setup/support.md).
3. Open the servant, CE, or friend selector.
4. For a servant or CE, select **Open support images** in the Atlas selector.
5. Select the entry.

In the selector, the arrow opens the images for inspection.
The list puts selected entries first, then favorites. FGA sorts names alphabetically within each group.

- **Servant:** FGA adds the servant and opens its settings. You can add each servant only once.
- **CE or friend:** Select a row to include it. Select the row again to clear the selection.

You can combine Atlas entries and stored images in one config.
The **Favorite** switch only changes the list order. Set the search requirements in **Preferred Support**.

## Troubleshooting

- **No supports found:** Clear the search field. Check the image category and [storage location](storage.md).
- **Missing support image:** Check the file after a rename or deletion. Select the correct image again in the config.
- **The artwork changed:** Capture a new image of the ascension or costume that the game shows.
- **Files exist but the list is empty:** Use **Settings → Storage → Reset Support Database** to scan the folder again.
