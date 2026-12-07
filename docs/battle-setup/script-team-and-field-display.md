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
See [Teams](teams.md). The party drives the Atlas labels
in the editor. Skill rows show servant names and faces. Skill buttons show skill names and
icons. The attack screen shows Noble Phantasm names. The action history shows the servant
behind each action. Each history row shows the servant, the face, the action, and the command
text.

The **field display** is the arrangement that the editor resolves commands against. Skill codes
`a` to `i` and the NP card buttons always refer to the three field slots. The editor tracks which
team member each field slot currently shows.

## Manage the Party

The **Teams** tab manages the global teams. Tap **Edit party** on the script summary to open
the party editor. Tap **Select team** in the party editor top bar to copy a global team into the
script. See [Teams](teams.md) for the team editor, the servant slots, the skill
versions, and the Mystic Code.

## Support Slots

A party position can be an **Owned** servant or a **Support** slot. See
[Teams](teams.md#choose-owned-or-support). The party screen marks a Support slot with a handshake
icon. The editor resolves the labels of a Support slot from the battle config's Preferred Support
settings:

- With exactly one enabled, Atlas-backed preferred servant, the editor shows that servant's name,
  face, Noble Phantasm, and skills, with a `(Support)` suffix.
- With several preferred servants, a stored-image entry, no entry, or no Atlas data, the editor
  shows the generic `Servant N (Support)` label.

Commands still target the team position, so the Support slot follows Order Change, manual switches,
and transformations like any other position.

## How the Field Display Is Derived

The editor replays the recorded entries of the script from the start. It derives the arrangement
from three sources:

| Source | Effect on the display |
| ------ | --------------------- |
| **Order Change action** | Swaps the chosen starting member's field slot with the chosen substitute's slot, exactly like the in-game Order Change. |
| **Manual switch** (see below) | Swaps any two display slots. |
| **Transformation skill** | From that entry on, the acting slot resolves the transformed form's name, face, NP, and skills. |

Recording an Order Change updates the field display automatically. No extra step is needed.
Deleting the newest action or restoring to an earlier action also reverts the arrangement, because
the arrangement is derived from the entry list up to the focused action.

A transformation applies from its entry onward. It stays attached to the party position, so it
travels with later Order Changes. A later transformation of the same slot replaces the earlier
form. This also covers transformations that revert.

## Swap Displayed Members Manually

**Swap displayed members** below the servant rows opens the swap dialog. The dialog lists the
**Starting Members** and the **Substitutes**. Each tile shows the face, the name, and the
`Servant N` identity of the member, so a swapped member keeps its original team number on its new
position. Tap one member, then another, to swap their displayed positions. Tap the selected member
again to clear the selection. The dialog closes when it records the swap.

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
| Stage-gated skill versions | Skill versions that only exist in certain costumes or ascensions are listed and can become the default selection. The special-skill flow prefers always-available versions. |
| Duplicate servants | The same servant can be placed in two slots, although the game forbids duplicates in one party. |
| Transformations of old records | Scripts recorded before transformations were tracked keep the original servant. Record the transformation again to track it. |
| Action-history labels | History rows keep the arrangement recorded with each action. A row falls back to the plain command when its recorded servant, skill, or Mystic Code no longer matches the party. |
| Skill version selection | The newest version is picked by the highest Atlas id. The data export does not carry the Atlas `priority` field, which the game uses for this. |

## Troubleshooting

| Problem | Review |
| ------- | ------ |
| Skill buttons show the wrong servant after an Order Change | The Order Change action must be recorded in the script. The display follows recorded actions, not the live game. |
| A slot shows the original servant after a transformation | The transformation skill must be recorded with its option in the script, and the Atlas data must contain the transformed form. |
| A Support slot shows the generic label | The battle config does not have exactly one enabled, Atlas-backed preferred servant. Review the Preferred Support settings. See [Support](support.md). |
| Translated names fall back to Japanese | The Atlas snapshot does not resolve the stored id. It updates when new Atlas data is downloaded. |

## Related Documentation

- [Script Maker Guide](script-maker.md) explains the editor, its screens, and command syntax.
- [Teams](teams.md) explains the global teams, the team editor, and the skill versions.
- [Config](config.md) explains battle configs and their scripts.
