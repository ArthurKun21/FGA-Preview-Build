---
title: Stage Tracking
description: Check how FGA detects a new wave and selects commands for the current turn.
tags:
    - battle
    - waves
    - tracking
---

# Stage Tracking

FGA uses the wave counter image to detect a change of stage.
It compares the images of the counter. It does not read the wave number from the text.

## How FGA detects a new wave

1. At the first stage check, FGA starts a wave and saves an image of the counter.
2. On later checks, FGA compares the counter with that image.
3. If the images match, FGA keeps the current wave.
4. If the images differ enough, FGA advances one wave and saves a new image.

The new wave starts with its first turn. If the previous wave ended early, FGA accounts for the unused command turns.
For example, if wave 1 ends in one turn, FGA skips the second turn of wave 1 and uses wave 2.

If you start in the middle of a quest, check the [script start point](../../../battle-setup/script-maker.md#set-the-start-point).
A screenshot alone cannot tell FGA how many waves you already completed.

## If the wave changes too early or too late

1. Check the wave and turn under **Remaining Commands** on the [pause screen](../script-control/auto-battle-exit-reasons.md#pauses-and-the-pause-screen).
2. Check that the game counter stays visible.
3. Check the [game area](../../../app/advanced.md#select-the-game-area-mode).
4. If the background changes behind the counter, try **Settings → Advanced → Thresholded stage counter detection**.
5. Test one quest before you change another setting.

Thresholded detection filters the background in both images.
Both modes use **Grayscale Similarity** from [Fine-tune](../../../app/fine-tune.md) for the comparison.
A higher value requires a closer match. A lower value can hide a real change.

If only this region misses its target, inspect the counter in [Coordinate Overrides](../../../app/coordinate-overrides.md).
Check the [exit switches](../../../battle-setup/config.md#script-exit) if a longer wave stops the script.
