---
title: Requirements
description: Check the Android version, storage access, and permissions that FGA needs to start automation.
tags:
    - requirements
    - setup
    - permissions
    - Android
---

# Requirements

FGA Preview requires **Android 8.0 (API level 26) or later**.
Check the version under **Settings → About phone → Android version** on your device.

## Start the service

FGA checks the following items when you start the service. It can skip a prompt if you already granted access.

1. If FGA cannot access its [storage location](storage.md), select a folder that FGA can read and write.
2. Allow **Display over other apps**. FGA uses this permission for the floating controls and dialogs.
3. Allow **Notifications** if Android asks. FGA uses notifications for progress, pauses, and results.
4. Enable the FGA accessibility service in Android settings. The service sends taps and swipes to the game.
5. Return to FGA.
6. Allow screen capture when Android asks.

FGA uses Android screen capture (Media Projection) to read the game screen.
It compares images of the screen with templates to identify buttons, cards, and results.

> [!WARNING]
> Screen capture can include other information on your screen. Close private content before you grant access.

## Prevent interruptions

If Android stops FGA during long runs, open **Settings → Advanced → Battery Optimization** in FGA.
Allow unrestricted battery use for FGA if your device offers this option.
Android can still interrupt a run.

## Troubleshooting

| Problem | Action |
| --- | --- |
| The floating button is missing | Check **Display over other apps**. Start the service again. |
| FGA cannot send taps | Check that Android lists the FGA accessibility service as active. |
| The service requests permissions again | Check notification access. Return to FGA after each change in Android settings. |
| Screen capture stopped | Start the service again. Accept the new request for screen capture. |
| The floating button covers a control | Follow the [placement instructions](../scripts/play-button-detection.md). |

See [Advanced Settings](advanced.md) for the permission controls and [Battle Launcher](../battle-setup/launcher.md) for the next steps.
