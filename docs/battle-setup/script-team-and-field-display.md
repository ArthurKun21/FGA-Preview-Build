---
title: Script Team and Field Display
description: Select the party of a battle script and understand how the Script Maker's field display tracks order changes, manual switches, and transformations.
tags:
    - battle
    - skills
    - configuration
    - script-maker
---

# Script Team and Field Display

A battle script has a **party**: up to six servant slots (three starting members, three
substitutes) plus one Mystic Code. The party belongs to the script. A script can copy a global
team to make its party. You manage global teams in the **Teams** tab.
See [Teams](teams.md). Choose a [battle appearance](teams.md#choose-a-battle-appearance) in
each owned slot to set its starting portrait, skills and NP. The party determines the Atlas labels in the editor.
Skill rows identify servants and skills by name and icon. The attack screen lists Noble Phantasm (NP) names.
Each history row identifies the servant, action, and command.

The **field display** is the arrangement that the editor resolves commands against. Skill codes
`a` to `i` and the NP card buttons always refer to the three field slots. The editor tracks which
team member occupies each field slot.

## Manage the Party

The **Teams** tab manages the global teams. Tap **Edit team for this script** on the script summary to open
the party editor. Tap **Select team** in the party editor top bar to copy a global team into the
script. See [Teams](teams.md) for the team editor, the servant slots, the skill
versions, and the Mystic Code.

## Support Slots

A party position can be an **Owned** servant or a **Support** slot. See
[Teams](teams.md#choose-owned-or-support). The party screen marks a Support slot with a handshake
icon. The editor resolves the labels of a Support slot from the battle config's Preferred Support
settings:

- With exactly one enabled preferred servant from Atlas, the editor displays the servant's name, face, NP, and skills.
  The name includes `(Support)`.
- With several preferred servants, a stored image, no entry, or no Atlas data, the editor uses `Servant N (Support)`.

Commands still target the team position, so the Support slot follows Order Change, manual switches,
and transformations like any other position.

## How the editor tracks positions

The editor replays the recorded entries of the script from the start. It derives the arrangement
from these sources:

| Source | Effect on the display |
| ------ | --------------------- |
| **Order Change action** | Swaps the chosen starting member's field slot with the chosen substitute's slot, exactly like the in-game Order Change. |
| **Manual switch** (see below) | Swaps any two display slots. |
| **Transformation skill** | From that entry on, the acting slot resolves the transformed form's name, face, NP, and skills. |
| **Transformation NP** | The attack uses the original form. Subsequent actions use the transformed servant. |
| **NP type choice** | After a recorded NP change, the attack picker and history label the servant's **Base NP** and omit its card type. |

Order Change updates the field display automatically.
After you delete commands, the editor uses the remaining actions to calculate the new positions.

A transformation applies from its entry onward. It stays attached to the party position, so it
travels with later Order Changes. A later transformation of the same slot replaces the earlier
form. This also covers transformations that revert.

In the party editor, [choose an ascension and optional costume](teams.md#choose-a-battle-appearance).
The equipped costume determines the portrait, skills and NP. **No costume** restores the saved ascension.
This also applies when the same costume fits several ascensions.

For example, start Mélusine in costume 11 or 12, then record skill 3 and **Transform**.
The next attack uses plain ascension 3 and her Buster NP. Deleting that transformation
restores her starting costume and Arts NP. Ptolemaîos can switch back with skill 3. Prelati and Flora change
only when you select the corresponding option. Aoko and Jekyll change after their NP.
Hyde has no usable NP. The party editor keeps the starting appearance for the next battle.

If the editor is still checking a selected NP, wait for the party data to load. If the
servant can no longer use that NP, tap its card in the attack order to deselect it. The other
cards keep their order. You can then choose **Next Turn** or **Next Wave**.

**Base NP** is the NP for the displayed appearance before any NP type choice. For example,
if you choose Quick with Space Ishtar's skill 2, the editor can identify her original NP
but cannot tell when the change expires. It keeps the Base NP label across turns, waves
and swaps. Deleting the choice or restoring the script to before it restores the usual
card type display.

Script Maker updates the field as you edit, assuming each recorded action succeeds. If another
NP clears the wave before a transformation NP fires, the game can differ from the preview.
The editor does not read the live battle screen.

## Swap Displayed Members Manually

1. Tap **Swap displayed members** below the servant rows.
2. Select a member from **Starting Members** or **Substitutes**.
3. Select a second member to swap their positions. Select the first member again to cancel the selection.

Each tile includes a face, a name, and the original `Servant N` number. The number stays with the member after a swap.

Script Maker records the swap as its own recorded entry that persists with the script. The swap
also appears in the action history. It never writes an Order Change command. It never reorders
the team.

In-game, Order Change only swaps a starting member with a substitute. A swap inside one row
(two starting members, or two substitutes) cannot happen in-game. The dialog asks for
confirmation before it records such a swap. Use it only to mirror an arrangement that the app
cannot record. For example, use it for a party order that you arranged in-game before the
battle.

## Known Limitations

| Limitation | Detail |
| ---------- | ------ |
| Legacy parties | A servant saved without an appearance keeps the previous skill and NP defaults. Choose an appearance to filter the available versions. |
| Duplicate servants | The same servant can be placed in two slots, although the game forbids duplicates in one party. |
| Transformations in older scripts | Older scripts can keep the original servant. Record the transformation again to track it. |
| Action-history labels | History rows keep the arrangement recorded with each action. A row falls back to the plain command when its recorded servant, skill, or Mystic Code no longer matches the party. |
| Skill version selection | FGA uses the highest applicable Atlas ID for the newest version. Review the skill in the party editor. |

## Troubleshooting

| Problem | Review |
| ------- | ------ |
| Wrong servant after Order Change | Check the recorded Order Change. The editor uses recorded actions. |
| Original servant after a transformation | Check the starting appearance and the recorded option or NP owner. Atlas must contain the new form. |
| Generic Support label | Check for exactly one enabled preferred servant from Atlas. See [Support](support.md). |
| Names appear in Japanese | Check for a new [Atlas release](../app/atlas.md#update-the-atlas-data). |

## Related Documentation

- [Script Maker Guide](script-maker.md) explains the editor, its screens, and command syntax.
- [Teams](teams.md) explains the global teams, the team editor, and the skill versions.
- [Config](config.md) explains battle configs and their scripts.
