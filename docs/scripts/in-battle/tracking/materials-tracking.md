---
title: Materials and Drop Tracking
description: How FGA tracks material drops during farming. Learn how FGA counts each enabled material and stops the script at your limit.
tags:
    - battle
    - materials
    - drops
    - farming
---

# Materials and Drop Tracking

Farming stops when **Remaining** reaches zero for **any enabled material**. FGA counts drops separately for each material and skips disabled materials.

## How Material Tracking Works

```mermaid
flowchart TD
    A[Quest Result Screen] --> B[Read Each Enabled Material]
    B --> C[Count the Matches in the Script Area]
    C --> D[Add the Drops to the Session Total]
    D --> E{One Material Reached Its Count?}
    E -->|Yes| F[Count This Run]
    F --> G[Stop farming and update counts]
    E -->|No| H[Go to the Next Run]
```

## Configuration

You set the materials and the counts in the Materials screen. See [Materials Selection](../../../battle-setup/materials.md) for the full steps.

Each tracked material stores three values.

| Value             | What it does                                                                  |
| ----------------- | ----------------------------------------------------------------------------- |
| **Remaining**         | The number of drops that FGA must still find for this material.               |
| **Refill count** | The count that FGA restores after this material reaches zero.                 |
| **Enabled**       | Whether FGA counts this material. FGA does not scan a material that is off.   |

You can also change the count and turn a material on or off in the Battle Launcher. The Battle Launcher shows the material limits of the selected battle config.

## How Detection Works

FGA checks [CE drops](ce-drops.md) first. If a CE reaches its limit, the script stops before it counts materials for that run.
Otherwise, FGA uses the same screenshot for each enabled material:

1. FGA loads the image for that material.
2. FGA searches the whole script area for that image.
3. FGA counts how many times the image occurs.
4. FGA adds that number to the session total for that material.

The search uses the full script area. More materials add more work to each drop screen.

## Tracking multiple materials

After each run, FGA compares each enabled material’s session total with its own **Remaining** count. If any total meets or exceeds its target, FGA counts that run and stops farming.

**Example:** You enable two materials. After collecting 3 Evil Bones and 2 Proofs of Hero, you reach the Evil Bone target. Farming stops even though you still need 3 proofs.

| Material | Remaining at start | Drops | After the session |
| --- | ---: | ---: | --- |
| Evil Bone | 3 | 3 | Disabled, reset to its refill count |
| Proof of Hero | 5 | 2 | Enabled, 3 remaining |

The exit message says **Farmed 5 materials**. It adds up all tracked drops for the summary only.

## Auto-Decrement

FGA updates the saved counts once when the farming script exits, including when you stop it manually.

1. FGA subtracts each enabled material's session total from **Remaining**.
2. When **Remaining** reaches zero or less, FGA disables that material.
3. FGA resets **Remaining** to **Refill count** for each material that reached its limit.

The count keeps your progress for the next session. This helps you farm toward a total goal across many sessions.

```text
Before the session:
- Bone count: 50

Drops in the session:
- Bone: 15

After the session:
- Bone count: 35
```

When a count reaches zero, FGA turns that material off and restores its count to the refill count. You must turn the material on again to track it.

## Exit Summary

The exit screen shows each tracked material with at least one drop and its session total. The ring around the material icon shows progress toward its target for that session.

## Material Rarity

FGA sorts materials into three rarities. The Materials screen uses one tab for each rarity.

| Tab        | Materials in this tab                                                          |
| ---------- | ------------------------------------------------------------------------------ |
| **Copper** | Proofs, bones, fangs, dust, and similar common items.                          |
| **Silver** | Seeds, feathers, gears, pages, and class pieces.                               |
| **Gold**   | Claws, hearts, dragon scales, and class monuments.                            |

Browse the **Copper**, **Silver**, and **Gold** tabs in the app for the full list. See [Materials Selection](../../../battle-setup/materials.md#find-and-remove-materials) for search and selection instructions.

## Tips for Best Results

1. **Track only the materials that you need**: More materials add more work to each drop screen.
2. **Count the drops first**: Do one test run and read the exit summary.
3. **Set the refill count first**: Set the refill count for future sessions, then set the count for this session.
4. **Clear the search** with the icon in the search field. **Clear all materials** removes all selections, including materials outside the search results.

## Troubleshooting

### FGA does not count a material

1. Make sure that the material is on.
2. Make sure that the material drops in your quest.

### FGA stops the script too early

One material can reach its count before the other materials. Check the count of each material that is on.

### The count seems wrong

1. Make sure that the full drop screen is on the screen.
2. Compare the exit summary with your inventory after the run.

### FGA does not reduce the count

FGA reduces the count one time when the script stops. FGA does not reduce the count when the session collects no drops.

## CE Drop Tracking

FGA tracks Craft Essence drops in a separate page. See [CE Drops](ce-drops.md).

## Related Documentation

- [Materials Selection](../../../battle-setup/materials.md) - Choose materials and set each count
- [Battle Launcher](../../../battle-setup/launcher.md) - Change the limits before a run
- [CE Drops](ce-drops.md) - Track Craft Essence drops
- [Exit Reasons](../script-control/auto-battle-exit-reasons.md) - Read the exit summary
- [Auto Battle](../auto-battle.md) - Overall battle automation
