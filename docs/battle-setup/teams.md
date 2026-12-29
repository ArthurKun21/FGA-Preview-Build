---
title: Teams
description: Create and manage global battle teams in FGA Preview. Place owned servants or a Support slot, select skill versions, equip a Mystic Code, and copy a team into battle scripts.
tags:
    - battle
    - configuration
    - servants
    - teams
---

# Teams

A team is a named party. A team has up to six servants and one Mystic Code. Slots 1 to 3 are the starting members. Slots 4 to 6 are the substitutes.

You can use one team in several scripts. Each script keeps a separate copy of the team.

Script Maker uses the copy to identify servants, skills, and Noble Phantasms.
The action history uses the same names and icons.

## Open the Teams Screen

Tap **Teams** in the main navigation bar. The screen lists each team with a preview. The title bar displays the number of teams, for example **3 teams**. When the list is empty, the screen displays a hint to create a team.

On a wide window, the team list and the open team display side by side. On a narrow window, each screen replaces the list. Tap the back arrow to return to the list.

## Manage the Team List

Each card has the team name, the notes row, and the preview. A team without notes displays **Empty Notes**.

The preview has three sections: **Starting Members**, **Substitutes**, and **Mystic Code**. The servant sections display one icon per slot. An empty slot displays its number. A Support slot displays a handshake icon. A team without a code displays a dash for the Mystic Code.

| Action | Use |
| ------ | --- |
| **Add** (floating button) | Create a team. The app names it **Team N** and opens its editor. The number skips names that already exist. |
| Tap a card | Open the team editor. |
| **Notes** row | Open the notes dialog. Enter the notes. Tap **Save**. |
| **Delete** (trash icon) | Delete the team. A confirmation dialog opens first. |

A script keeps its party when you delete the team. The party is an independent copy.

## Edit a Team

The editor lists the notes row, the Mystic Code row, and the six servant slots. The slots have two groups: **Starting Members** (slots 1 to 3) and **Substitutes** (slots 4 to 6).

A filled Owned slot displays the servant name and **Position N**. A Support slot displays **Support** and **Position N**. An empty slot displays **Empty slot** and **Generic configuration**.

| Action | Use |
| ------ | --- |
| **Edit** (pencil icon) | Rename the team. Enter a name. Tap **Save**. |
| **Notes** row | Open the notes editor. Enter the notes. Tap **Save** (check icon). **Back** discards the notes. |
| Tap a slot, empty or filled | Open the servant detail for that slot. |
| Drag the handle of a filled slot | Move or swap the servant. The app saves the order when the drag ends. |
| Tap **Mystic Code** | Open the Mystic Code screen. Without a code, the picker opens. |

Drag a filled slot by its handle. A drop on another servant swaps the two servants. A drop on an empty slot moves the servant to the empty slot.

The name saves when you tap **Save** in the rename dialog. The notes save when you tap **Save** in the notes editor or the notes dialog. The Mystic Code saves when you pick it. The servant order saves when the drag ends. Only the servant detail keeps a draft.

The top bar displays the team name. A team without a name displays **Team**.

The servant draft belongs to one team. When you open another team, the app discards the draft.

## Choose a Servant

The servant detail has two tabs: **Owned** and **Support**. The **Owned** tab displays the servant in the slot.

An empty slot displays a message and the **Select servant** button. Tap **Select servant** to open the picker.

The picker lists the servants from the Atlas data. The top bar has a search field and **Display options**. The picker highlights the current servant. Tap a servant to place it in the slot. The app selects the newest Atlas skill version for each skill slot.

**Display options** sets the view, the sort order, the rarity filter, and the class filter.

The placement and the skill versions stay in the servant detail as a draft. Tap **Apply** to save them and return to the editor. The app disables **Apply** when there are no changes.

A filled Owned slot has these actions:

| Action | Use |
| ------ | --- |
| **Change servant** | Open the picker. Choose the new servant. The change stays in the draft until you tap **Apply**. |
| `Remove servant` | Clear the slot. The app saves the change and returns to the editor. |

### Choose Owned or Support

- **Owned** holds a servant that you pick from the Atlas data. See [Select a Skill Version](#select-a-skill-version).
- **Support** uses the battle config's Preferred Support servant. The slot stores no servant data of its own. The Script Maker displays the preferred support that the battle uses.

A team has no battle config. The Support tab displays **Using Preferred Support** only. It does not list the preferred servants.

A team can have one Support slot. When you apply Support to a new position, the app clears the previous Support position. The app also clears the owned servant and the skill versions of the new position. The Support tab displays a note when the change would clear a servant or another Support slot.

Tap **Back** to keep the owned servant.

A Support slot has no stored servant. If you select **Owned** and tap **Apply**, the slot becomes empty.
Select a servant to fill it. The Support tab also lets you clear the slot.

### Choose a Battle Appearance

On the **Owned** tab, choose the portrait that matches your servant in FGO. New placements
start at **Ascension 1**. For Prelati, choose the starting servant first. Then select an
ascension and, optionally, a numbered costume. Atlas supplies the pictures and numbers.
The list can include story costumes, so check which ones you can equip in the game.

- A costume lists its compatible ascensions when known. Selecting it keeps your current
  ascension if possible. Otherwise, the editor selects the lowest compatible ascension.
  A costume without a restriction keeps your current ascension.
- Choosing an incompatible ascension clears the costume. Choose **No costume** to return to the selected ascension.
- For example, Mélusine's costumes 11 and 12 select ascensions 1 and 2 respectively.
  Costume 13 fits ascensions 3 and 4. If you save costume 13 at ascension 4, **No costume** restores the final portrait.

The portrait, Noble Phantasm and available skills update together. For example, U-Olga Marie
uses one set of skills in ascensions 1–2 and another in ascensions 3–4. An early appearance
assumes the servant has already unlocked all skills. FGA keeps your chosen skill versions
where available. Tap **Apply** to save. You still need to equip the appearance in FGO.

Existing teams keep their original choices until you select an appearance. A Support slot
continues to use Preferred Support.

### Select a Skill Version

A servant can have several versions of one skill, for example a rank-up version. The servant detail lists versions available for the selected appearance.

- When a skill slot has more than one version, the versions display as tabs. Tap a tab to select the version for the slot.
- When a skill slot has one version, the detail displays one row. The row has no tabs.
- The row displays the skill name, the icon, and the description.
- The app selects the newest version by default.
- A skill slot without Atlas data displays **Generic configuration (skill not yet released)**.
- When the Atlas data cannot resolve the servant, the header states that the Atlas data is unavailable. Each skill slot displays the generic configuration.

The skill selection is a draft. Tap **Apply** to save it and return to the editor.

## Equip the Mystic Code

The editor row displays **No mystic code set** when the team has no code. Tap the row to open the picker. When the team has a code, the row displays the code name. Tap the row to open the Mystic Code screen.

The Mystic Code screen lists the equipped code and its skills. It has these actions:

| Action | Use |
| ------ | --- |
| **Change mystic code** | Open the picker. Tap a code to equip it. The app saves the code and closes the picker. |
| **Clear** (trash icon) | Clear the code. The team then uses the generic Master Skill configuration. |

The picker has a search field and **Display options**. The picker highlights the equipped code. **Display options** sets the view and the sort order.

The Mystic Code screen and the picker have the gender toggle in the top bar. Tap it to switch the Mystic Code icons in the app between the male master and the female master.

## Use a Team in Several Scripts

Several scripts can copy the same team. Each script runs with its own copy. When you edit the team, the copies do not change.

Open **Select team** in the party editor. Use **Reset script team** to copy the saved team into the script.
Use **Replace saved team** to copy the current party into Battle Defaults.
See [Script Management](script-management.md#copy-changes-between-teams) for the effects of each action.

## Troubleshooting

| Problem | Review |
| ------- | ------ |
| A script card has empty party slots | The script has no party. Select a team from the party editor. See [Select the Team](script-maker.md#select-the-team). |
| The Mystic Code does not apply to a script | Review the local edits. Use **Reset script team** in the team selector to replace the copy. |
| History rows display the command only | The party changed after you recorded the actions. The rows display the Atlas data again when the party matches. See [Script Team and Field Display](script-team-and-field-display.md). |
| A servant slot displays only a number | The slot is empty. |
| A servant slot displays a stored name without a face | The Atlas data cannot resolve the servant. The slot uses the generic configuration. |
| A skill slot displays **Generic configuration** | The Atlas data has no skill for the slot yet. |
| The Support tab displays only **Using Preferred Support** | Teams are global. The battle config supplies the preferred support. |

## Related Documentation

- [Script Maker Guide](script-maker.md) explains the editor and the team selector.
- [Script Team and Field Display](script-team-and-field-display.md) explains how the editor maps the team to the field slots.
- [Config](config.md) explains battle configs and their scripts.
