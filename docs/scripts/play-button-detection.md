---
title: Play Button Detection
description: Position the floating play button on Android so that it does not cover game controls or text.
tags:
    - scripts
    - play button
    - troubleshooting
search:
    boost: 2
---

# Play Button Detection

On Android, FGA checks the floating button position before it [selects a launcher](in-battle/script-control/screen-detection.md).
If the position is outside the recommended area, FGA can open a warning first.

![Example of the position warning](../assets/other-scripts/play-button-error.png)

## Move the button

1. Close the warning with **Cancel**.
2. Press and hold the floating button.
3. Drag it toward the bottom left corner.
4. Release the button where it leaves the game controls visible.
5. Tap the button again to open the launcher.

![Floating button near the bottom left corner](../assets/other-scripts/play-button-placement.png)

FGA checks the button position against the game area dimensions.
The horizontal position must be in the left half.
The vertical position must be at least five eighths of the way down.
The check uses the button position. It cannot tell whether the button covers a specific control.

## Disable or restore the warning

> [!WARNING]
> If the button covers a label or icon, FGA can miss the image even with the warning off.

Select **Ignore further warning about play button's location** in the warning screen to suppress future warnings.
The change applies immediately.
You can also change **Ignore warning about play button's location** under **Settings → Advanced**.
Disable that option to restore the warning.

If the warning persists, check the [game area](../app/advanced.md#select-the-game-area-mode).
If the floating button is missing, check the [Android permissions](../app/requirements.md).
