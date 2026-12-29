---
title: Card Shuffle
description: Choose the wave and condition for a card shuffle. Check the Mystic Code before you start.
tags:
    - battle
    - cards
    - shuffle
    - optimization
---

# Card Shuffle

FGA can request a new hand when the current hand meets your shuffle condition.

## Overview

1. Equip a Mystic Code whose third skill shuffles the hand.
2. Open **Additional Settings** in the battle config.
3. Select **Shuffle cards**.
4. Select the condition and the wave.

> [!WARNING]
> FGA uses the third Mystic Code skill. If you equip a different code, FGA can activate a different skill.

## Key Features

- **A condition**: FGA shuffles only when the condition is met.
- **One wave**: you choose the wave that can cause a shuffle.
- **One shuffle per battle**: FGA attempts at most one shuffle per battle.
- **Automatic detection**: FGA reads the hand and tests your condition.

## Shuffle Conditions

| Condition | FGA shuffles when |
| --------- | ----------------- |
| **None** | Never. This is the default. |
| **No effective cards** | The hand has no card with the Weak affinity. |
| **No cards matching NP** | The attack uses at least one NP. No face card belongs to any of the selected NP positions. |

The **Wave** stepper sets the wave that can cause a shuffle, from 1 to 3. The stepper appears when you select a condition other than **None**. The default wave is 3.

## How the Shuffle Check Works

```mermaid
flowchart TD
    A[Open the attack screen and read the cards] --> B{Is this the configured wave?}
    B -->|No| C[Use the cards]
    B -->|Yes| D{Did this battle already shuffle?}
    D -->|Yes| C
    D -->|No| E[Test the condition]
    E -->|Condition met| F[Cast the shuffle skill and read the cards again]
    E -->|Condition not met| C
    F --> C
```

## Condition Details

### No Effective Cards

FGA counts the face cards that have the Weak affinity. A card is effective when the servant of that card has a class advantage against the enemy.

```text
Your servants: Caster, Caster, Saber
Enemy: Lancer

Hand: five cards from the two Casters

Cards with the Weak affinity: none
Result: FGA shuffles
```

### No Cards Matching NP

FGA reads the field slot of each NP in the attack sequence. It then counts the face cards that belong to those slots.

```text
Sequence: NP of field slot 1, then two face cards

Hand: slot 1 has no cards. Slot 2 has three cards. Slot 3 has two cards.

Face cards in field slot 1: none
Result: FGA shuffles
```

The condition does nothing when the sequence clicks no NP.

## Card Affinity

FGA reads the affinity of each face card.

| Affinity | Meaning |
| -------- | ------- |
| Weak | The servant has a class advantage |
| Normal | The classes are neutral |
| Resist | The servant has a class disadvantage |

See [Face Card Priority](face-card-priority.md) for the full code of a card.

## Limitations

### The Mystic Code Skill

The shuffle needs the third skill of your Mystic Code.

- Not every Mystic Code has a shuffle skill.
- The skill has a cooldown.
- Check the Mystic Code that you equip.

### One Shuffle Per Battle

FGA can shuffle once on the specified wave. A shuffle does not guarantee a better hand.

### A Random Result

The new hand is random.

- You can get the same cards.
- A card with a class advantage is not guaranteed.
- The distribution of the cards of a servant is random.

## Shuffle and Card Selection

| Feature | Shuffle | Card priority |
| ------- | ------- | ------------- |
| Purpose | Get a new hand | Pick the best card from the hand |
| When | Before the selection | During the selection |
| Random | Yes | No |

Both features work together:

1. FGA reads the hand.
2. FGA tests your shuffle condition on the wave that you set.
3. If the condition applies, FGA uses the skill once and reads the new hand.
4. FGA applies the card rules to the resulting hand.

## Tips

1. Use **No effective cards** to try for a hand with a class advantage.
2. Use **No cards matching NP** on the turns where a brave chain matters.
3. Check that your Mystic Code has a shuffle skill.
4. Keep **None** when you want the fastest clear.

## Troubleshooting

### FGA does not shuffle

- Check that the condition is not **None**.
- Check that the wave matches the wave of the turn.
- Check whether FGA already used the shuffle skill in this battle.
- Check whether the hand meets the shuffle condition.

### FGA shuffles too often

Review the condition. Select **None** to disable the shuffle.

### The new hand is not better

The new hand is random. You can get the same cards.

### The shuffle skill does nothing

- The skill can be on cooldown.
- Your Mystic Code can have no shuffle skill.

## Related Documentation

- [Face Card Priority](face-card-priority.md) - The card sort that runs after the shuffle
- [Card Simulation](card-simulation.md) - Test a hand without the game
- [Battle Config](../../../battle-setup/config.md#additional-settings) - Set the shuffle condition
