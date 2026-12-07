---
title: Template Overrides
description: Change the image that FGA uses for a template on one game server. Use the JP templates before FGA adds the images of your server. Fix detection when the artwork of your game server changed.
tags:
    - app
    - settings
    - template-override
    - images
---

# Template Overrides

## Overview

FGA finds buttons, screens, and other game elements by matching the screen against images. FGA stores the images of every game server with the app. The servers are NA, JP, CN, TW, and KR.

A template override changes the image that FGA uses for one template on one server. FGA then uses the image of another server for that template.

The JP server receives the game updates first. The app receives the updated JP templates first, and the templates of the other servers later. An override to JP gives your scripts the new templates at once. You then do not wait for the app update of your server.

A server can have no image for a template. FGA then uses the NA image for that server. An override can change this behavior.

Use an override also when a script does not find a game element. A common cause is a change of the artwork on your server.

## How to Access

### From the Settings

1. Open FGA.
2. Tap **Settings** in the main navigation bar.
3. Tap the **Fine-tune** tab.
4. Tap the **Template Overrides** button.

The Template Overrides screen opens beside the settings list.

### From the Home Screen

1. Open the Home screen.
2. Find the **Fine-tune** section.
3. Tap the **Template Overrides** item.

The item shows the number of templates with an override.

> [!NOTE]
> **Tap and click**
>
> This guide uses "tap" for a touch action. On the desktop app, use a mouse click.

## Key Features

### Template List

The template list shows every eligible template. Each row shows the template name, the script modes of the template, and a preview image. Rows with an override also show the number of overridden servers, for example "2 servers overridden". Templates with an override sort to the top of the list.

Use the search field at the top to find a template by name. Tap the filter button to show only the templates of one script mode.

The list shows templates that you cannot override under "Not eligible for overriding — one template is used for all servers". A tap on these rows does nothing.

### Template Detail

Tap a template to open its detail screen. The detail screen shows one row for each server: NA, JP, CN, TW, and KR. Each row shows the server name and the image that FGA uses for that server.

A row shows "Uses JP image" when an override is active. The row then shows a **Reset to default** button. A row shows "Uses NA image by default" when the server has no image of its own.

### Source Server Picker

Tap a server row to open the source server picker. The picker lists every server that has an image for the template. The server of the row that you tapped is not in the list.

Each row of the picker shows a preview image. The row of the active source shows "Current". Select a server. Tap **Apply**.

The **Apply** button stays disabled while your selection is the current source.

## Override a Template

1. Open the Template Overrides screen.
2. Find a template with the search field or the filter.
3. Tap the template. The detail screen opens.
4. Tap the row of the server that you want to change. The source server picker opens.
5. Select the server with the image that you want FGA to use.
6. Tap **Apply**. The detail screen shows the new image.

## Reset an Override

1. Open the detail screen of the template.
2. Tap **Reset to default** on the row of the server.
3. FGA removes the override. The server then uses its default image again.

## How Overrides Work

- FGA stores the template images of all servers with the app. An override does not add a new image. It selects the image of another server.
- The app stores one override for each server and template in its database. Overrides stay after a restart.
- FGA reads the overrides when a script starts. The overrides apply for the whole script run.
- An override applies to its target server. A script that runs against another server does not use it.
- BetterFGO app variants follow the overrides of their base server. An override for NA also applies to NA (Better FGO).
- The app removes an override that no longer works, for example when an update removes the template. This happens at the start of the next script. The server then uses its default image again.
- A template is eligible when at least two servers have an image for it. Templates with one image for all servers are not eligible.

## Tips for Best Results

1. **Look at the preview images first.** Select a server whose image looks like the image on your screen.
2. **Use JP after a game update.** JP receives the game update first. Override the changed templates to JP. Reset the overrides when FGA adds the updated templates of your server.
3. **Change one server at a time.** Run the script after each change. You then know which change caused the difference.
4. **Reset after a game update.** An update can restore the artwork of your server. Then reset the override, and run the script again.

## Troubleshooting

| Problem | Solution |
| :--- | :--- |
| **FGA does not find a game element after a game update** | The artwork of your server changed. Override the template to JP. JP receives the game update first. Or reset the override |
| **The override has no effect** | Overrides apply only while a script runs. Check that the script runs against the server of the override |
| **FGA uses the NA image for your server** | Your server has no image for that template. Create an override to a server with a better image |
| **The Apply button does not work** | Your selection is the current source. Select another server |
| **A template is not in the list** | The template is not eligible. One image serves all servers |
| **The script taps wrong elements after an override** | The override image does not match your screen well enough. Select another server, or reset the override |

## Related Documentation

- [Settings](settings.md)
- [Support Image Maker](../scripts/support-image-maker.md)
- [Screen Detection](../scripts/in-battle/script-control/screen-detection.md)
