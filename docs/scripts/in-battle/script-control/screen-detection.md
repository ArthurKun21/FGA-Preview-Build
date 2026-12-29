---
title: Automatic Screen Detection
description: Understand how FGA selects a launcher and recognizes screens during a battle.
tags:
    - battle
    - screens
    - detection
---

# Automatic Screen Detection

## When you tap the floating button

On Android, FGA checks the [button position](../../play-button-detection.md) first unless you disabled the warning.
It then uses one screenshot to select a setup screen. The first match determines the result.

| Visible feature, in search order | Setup screen |
| --- | --- |
| Friend Point summon banner or continue button | [Friend Point Gacha](../../friend-point-gacha.md) |
| Lottery cost on NA or JP, or the finished box indicator on other servers | [Lottery](../../lottery.md) |
| Silver or gold embers in the left third of the game area | [Gift Box](../../gift-box.md) |
| Support setup button | [Battle Launcher](../../../battle-setup/launcher.md) with a [Support Image Maker](../../support-image-maker.md) action |
| Craft Essence enhancement banner | [Level CE](../../auto-level-ce.md) with a target, or [CE EXP Bomb](../../auto-ce-exp-bomb.md) with an empty slot |
| Skill enhancement banner | [Level Skills](../../auto-level-skills.md) |
| Servant auto-select control, ascension banner, or grail banner | [Level Servant](../../auto-level-servant.md) |
| Append enhancement banner | [Level Append](../../auto-level-append.md) |
| No match | Battle Launcher |

If the wrong launcher opens, cancel it. Close game dialogs and wait for the correct screen to appear.
Check that the floating button does not cover the indicator. Try again.

## During a battle

FGA checks one screenshot per pass. It selects at most one action for that screenshot.
Before the first action completes, each enabled check can run on every pass.
After that, FGA changes the order and frequency of checks according to the last action.

For example, after support selection, FGA gives quest setup screens higher priority.
During combat, it checks battle screens more often. After the battle, it checks result screens more often.
The loop includes a half-second wait after each pass. Actions and [timing settings](../../../app/fine-tune.md) affect the time between screenshots.

| Screen | What FGA does |
| --- | --- |
| Quest menu or repeat prompt | Selects the quest or repeats it. Checks AP and run limits. |
| Support and party | Applies the support mode and [party selection](party-selection.md). |
| Battle or attack screen | Runs the turn commands and selects cards. |
| Connection error | Selects **Retry** when it recognizes the prompt. |
| Withdrawal prompt | Follows the [withdrawal setting](withdraw.md). |
| Bond, drops, and rewards | Updates statistics, checks stop conditions, and saves the requested screenshots. |
| Friend request | Sends or declines the request according to the server and config settings. |

## If FGA waits on one screen

1. Pause the script before you change the game screen.
2. Check for a manual support request, a game prompt, or a connection error.
3. Check the game server and the [game area](../../../app/advanced.md#select-the-game-area-mode).
4. If the image changed, compare [Template Overrides](../../../app/template-overrides.md).
5. If the location changed, check [Coordinate Overrides](../../../app/coordinate-overrides.md).

Start a new script after you change an override.
