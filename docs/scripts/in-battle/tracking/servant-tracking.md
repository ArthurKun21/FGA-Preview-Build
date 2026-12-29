---
title: Servant Tracking
description: Learn how FGA identifies servants, follows changes in the front line, and assigns cards to servants.
tags:
    - battle
    - servants
    - tracking
---

# Servant Tracking

A **team slot** identifies one of the six starting positions in the party.
A **field slot** identifies one of the three positions currently on the battlefield.
The servant in a field slot can change during a battle.

## How FGA identifies servants

At the start of a run, FGA resets the field positions and the order of substitutes.
At the start of a turn, FGA checks which positions contain servants.
It compares the current portraits and support indicators with earlier images.

FGA can open the servant details in the game. It captures a face card and checks the Noble Phantasm (NP) card type.
These images help FGA identify the owner of a card. FGA can reuse images in later turns and runs.
If it cannot identify an NP type, it treats that type as unknown.

## Changes during battle

| Event | Effect |
| --- | --- |
| Order Change | FGA updates the positions of the starting member and substitute. |
| A servant leaves the field | FGA checks the replacement against the expected order of substitutes. |
| No expected substitute remains | FGA can mark the position as unknown. |
| A different support occupies a support position | FGA captures new images for the support. |
| A transformation changes the portrait | FGA can refresh the face image and NP type. |

For example, after servant 4 replaces servant 1 on the left, a skill for field position 1 acts on servant 4.
Use [Script Maker](../../../battle-setup/script-team-and-field-display.md) to review the expected order.
The editor uses recorded actions. During automation, FGA also uses the game screen.

## Settings that affect card identification

**Treat Support like own Servants** in [Battle settings](../../../app/global-battle.md#treat-support-servants-like-your-own)
disables the support badge check. This can help when effects cover the badge.
If two servants have the same portrait, the script can confuse their cards.

**Skip servant face-card checks** in the [card rule](../../../battle-setup/card-priority.md) skips the servant details for face matching.
FGA cannot reliably apply servant priority, Brave Chains, or custom card selections without that information.
It can still use card type and affinity.

## Troubleshooting

1. Compare the party order in the game with the [party slot](../script-control/party-selection.md).
2. Check the starting members and substitutes in the script.
3. Check each Order Change command.
4. Check both face-card settings before you change the card rule.
5. Test the rule in [Card Simulation](../card-selection/card-simulation.md).

The simulation tests your rule with the hand you supply. It cannot test image recognition in the game.
