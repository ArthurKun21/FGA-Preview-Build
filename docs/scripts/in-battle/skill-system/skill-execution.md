---
title: Skill Execution During Battle
description: Check how FGA uses skills, Command Spells, Order Change, and attack commands during a turn.
tags:
    - battle
    - skills
    - commands
---

# Skill Execution During Battle

Use [Script Maker](../../../battle-setup/script-maker.md) to enter commands.
The examples below explain the codes that the editor generates.

## Prepare a turn

1. Select the [active script](../../../battle-setup/script-management.md) for the config.
2. Check the [team positions](../../../battle-setup/script-team-and-field-display.md) and Mystic Code.
3. Select the enemy if the turn requires a specific target.
4. Add the skills in the order that the game must use them.
5. Select the target or special option for each skill that needs one.
6. Open **Attack** to set the card sequence.
7. Select **Next Turn in same wave** or **Next Wave**.

FGA checks the wave and turn before it runs the commands.
An explicit enemy target takes priority over [Auto Target](auto-target.md).
With **Manual Battle Config** on, you control the skills and cards in the game.

## Skill positions

| Source | First skill | Second skill | Third skill |
| --- | --- | --- | --- |
| Servant in field position 1 | `a` | `b` | `c` |
| Servant in field position 2 | `d` | `e` | `f` |
| Servant in field position 3 | `g` | `h` | `i` |
| Mystic Code | `j` | `k` | `l` |

The letters refer to the current field positions. For example, `a1` uses the first skill of the left servant on that servant.
For a standard formation, `t2` targets the middle enemy.
FGA adjusts the ally buttons when only one or two servants remain.

For several choices in one skill, use [Custom Target](../../../battle-setup/script-maker.md#build-a-custom-target).
FGA taps the targets in sequence. For example, `e([Ch2A]2)` selects an option and then the second servant.

## Order Change

Use a Mystic Code with Order Change. Select one starting member and one substitute.
For example, `l[x13]` swaps starting member 1 with substitute 3.
Later commands use the new positions.
**Swap displayed members** changes the editor view only. It cannot cause a swap in the game.

## Command Spells

> [!WARNING]
> Each use consumes a Command Spell. Check the available spells in the game before you start.

Select **Command Spell** and choose a spell. Select a servant for each use.
The script can contain up to three spell commands.

| Example | Effect |
| --- | --- |
| `o1` | Charge the Noble Phantasm (NP) of servant 1. |
| `p2` | Restore the HP of servant 2. |

FGA stops if it cannot detect the spell prompt.
These commands cannot revive the party after [defeat](../script-control/withdraw.md).

## Attacks

`4`, `5`, and `6` identify the NPs of field positions 1, 2, and 3.
Inside braces, `N` reserves a place for a command card.
For example, `{4N5}` uses NP 1, a command card, then NP 2.
The [card rule](../../../battle-setup/card-priority.md) controls the command card choice.

## Troubleshooting

| Problem | Action |
| --- | --- |
| A target tap comes too soon | Increase **Skill Delay** under [Fine-tune](../../../app/fine-tune.md). |
| A turn starts too soon | Check **Wait before Turn**. For a raid, check **Raid Delay**. |
| FGA selects the wrong servant after a swap | Check the starting order and [servant tracking](../tracking/servant-tracking.md). |
| FGA uses the wrong commands | Check the [wave counter](../tracking/stage-tracking.md), start point, and active script. |
| Command processing stops | Read the [exit reason](../script-control/auto-battle-exit-reasons.md). |
