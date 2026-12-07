---
title: Battle Configs and Scripts Since pre-2614
description: A summary of the battle config and script changes since the pre-2614 build. This part covers config structure, Teams, Script Maker, command card rules, farming limits, and features that are gone.
categories:
    - Announcements
tags:
    - battle configs
    - scripts
    - command cards
    - teams
    - farming
    - changelog
date:
    created: 2026-12-07
---

# Battle Configs and Scripts Since pre-2614

This guide is part 1 of a series about the changes since the `pre-2614` build. The `pre-2614` build dates from June 2026. This part covers battle configs, teams, scripts, command cards, farming limits, and features that are gone. [Part 2](atlas-data-and-support-selection-since-pre-2614.md) covers Atlas data and support selection. [Part 3](app-scripts-and-backup-since-pre-2614.md) covers the app, the other scripts, and backup.

The battle config storage changed from text keys in a settings file to protobuf files. The post [Battle Configs Migrate to Protobuf](battle-configs-migrate-to-protobuf.md) explains that storage change in detail. This post explains what the new storage makes possible and what else changed.

<!-- more -->

## Overview

A battle config now holds these groups:

| Group | What it controls |
| ----- | ---------------- |
| **General** | Name and notes |
| **Battle Scripts** | The active script, the script summary, and the exit switches |
| **Farming** | Game servers, the party slot, the default limits, and the tracked materials |
| **Command Card** | The active command-card rule and its summary |
| **Support** | The support class, the selection mode, and the preferred supports |
| **Raid** | The raid delay and the intro skip |
| **Additional Settings** | Target selection and card shuffling |
| **Records** | Read-only usage statistics |

The largest structural change is that a config can hold more than one battle script and more than one command-card rule. A script also holds its own party. Teams are global, and a script copies a team into its own party.

## Multiple Battle Scripts

A battle config now holds a list of battle scripts. Each script has its own name, notes, commands, start point, and party. FGA runs only the active script.

- The **Active** row shows one pill for each script. Tap a pill to change the active script.
- The up and down arrows in the script list also change the active script.
- Create, copy, and delete a script from the Script Maker.
- A copy keeps the commands, the party, the notes, and the start point of the source script.
- You cannot delete the last script in a config.

The start point applies to the first run only. Later runs start at the first command. If the start point is no longer valid, FGA starts at the first command.

The two exit switches apply to the whole config, not to one script:

- **Out of Commands Exit** ends the battle when the script has no commands left.
- **Off-script Exit** ends the battle when the battle reaches a wave or turn that the script does not define.

## Teams and Parties

**Teams** is a new main destination. A team is a named party with up to six servants and one Mystic Code. Slots 1 to 3 are the starting members. Slots 4 to 6 are the substitutes.

Teams are global. You create a team one time. When a script selects a team, the script copies the team into its own party. Later changes to the team do not change the copy. Use **Overwrite with defaults** in the party editor to copy the team again.

Each party slot has an ownership type:

| Type | Behavior |
| ---- | -------- |
| **Owned** | The slot holds a servant from the Atlas data. You can select the skill version for each skill slot. |
| **Support** | The slot uses the preferred support servant of the battle config. The slot stores no servant data of its own. |

A party can have one Support slot. When you apply Support to a new slot, FGA clears the previous Support slot.

The party supplies the Atlas labels in Script Maker. The labels include servant names and faces, skill names and icons, and Noble Phantasm names. The action history uses the same labels.

## Script Maker

The **Skill Maker** screen is now **Script Maker**. It is a visual editor for the commands of a script.

- Select a command type and its targets. The editor writes the command for you.
- The editor groups the commands by wave and turn.
- The **Action History** pane records each action in order. Select an action to continue after it. Open the pane to restore an earlier state. There is no redo.
- **Delete** deletes the newest action. **Clear All** empties the script.
- The **History** button opens the action history on a narrow screen. On a wide screen, the history pane stays open next to the editor.
- The party editor opens from the script summary. You can select a team, edit the party, and set the Mystic Code.
- The command card preview shows the card setup for the current wave and turn.
- A custom target maker builds ordered target sequences for skill commands.
- Atlas data supplies the servant, skill, Mystic Code, and Noble Phantasm labels.

The manual command editor is gone. Use the visual wave and turn editor for all command changes. See [Script Maker Guide](../../battle-setup/script-maker.md) and [Teams](../../battle-setup/teams.md).

## Command Card Rules

A config now holds a list of named command-card rules. One rule is active. FGA uses the active rule to pick attack cards.

The rule list works like the script list:

- Tap a rule card to edit that rule without changing the active rule.
- Tap a pill in the **ACTIVE** selector to change the active rule.
- **Add** creates a rule. **Copy** duplicates a rule. **Delete** deletes a rule after a confirmation.
- You cannot delete the last rule.

Each rule holds one setting for all waves and turns: **Skip servant face-card checks**. When this switch is on, FGA does not identify the servant on each face card. Servant priority, brave chains, and custom card matching then have no effect. Card type and affinity priorities still apply.

Each wave and turn holds its own card options:

- Card priority order
- Critical-star priority
- Servant priority and the servant order
- Brave chain behavior
- Chain priority
- Exact custom card picks
- Rearrange cards

A rule can hold up to four waves. A wave can hold several turns. Deleting the only turn in a wave deletes the wave.

### Chain Priority

Chain priority is new. It is an ordered list of chain types. FGA reads the list from top to bottom and uses the first chain that it can form.

The chain types are **Mighty**, **Buster**, **Arts**, **Quick**, and **Avoid**. Drag a type to change its order. Tap the eye icon to hide a type. FGA never tries a hidden type.

Turn on **Use Chain Priority** on a wave and turn entry to use the list. See [Chain Priority](../../scripts/in-battle/card-selection/chain-priority.md).

### Custom Card Picks

Each wave and turn can hold an ordered list of exact three-card picks. FGA reads the list from top to bottom.

- A pick matches when all three cards are in the hand.
- A match has the highest priority. It replaces the card sort, the chain rules, and the rearrange rule.
- The **NP** button is off. A pick can hold face cards only.

See [Custom Card Priority](../../scripts/in-battle/card-selection/custom-card-priority.md).

### Card Simulation

The **Simulation** row opens a card simulator for the selected wave and turn. Build a hand of five face cards and three NP cards. The simulator shows the pick, the priority order, the ranked results, and each step of the decision pipeline. The simulator does not change the config. See [Card Simulation](../../scripts/in-battle/card-selection/card-simulation.md).

## Farming Limits

### Materials

Each tracked material now has its own count and default count. FGA counts each enabled material alone. FGA does not add the counts together.

FGA stops the script when one enabled material reaches its **Count**. The exit reason is **Limit Materials**. When a count reaches zero, FGA disables the material and restores its **Default Count**.

The **Configs** controls store a global default for each material. **Save** stores the current values. **Load** applies the saved values to the material in the config. The **Configs** section also has a control that deletes the saved default.

> [!WARNING]
> **A migrated material limit farms longer**
>
> An old config with one limit of 5 stopped after 5 drops in total. The same config now stops when one tracked material reaches 5 drops. Check the material counts in your migrated configs.

See [Materials Selection](../../battle-setup/materials.md).

### Teapots and Storm Pods

A config can limit Stargazer's Teapots and Ordeal Call Storm Pods.

- **Teapots** ends the run after FGA uses the set number of teapots.
- **Ordeal Call Storm Pods** ends the run after FGA uses the set number of pods. The range is 1 to 9. FGA uses this limit only for non-Ordeal Call quests.

The **Skip Consumables Check** switch stops FGA from managing both consumables. The switch also disables the Teapots limit. See [Teapots](../../scripts/in-battle/resources/teapots.md) and [Storm Pods](../../scripts/in-battle/resources/storm-pods.md).

### Default Run Configuration

Each config sets its own default values. FGA restores a default value when a limit reaches zero.

| Item | Default range | Limit range |
| ---- | ------------- | ----------- |
| Runs | 1 to 300 | 1 to 999 |
| CEs | 1 to 300 | 1 to 999 |
| Teapots | 1 to 300 | 1 to 999 |
| Ordeal Call pods | 1 to 9 | 1 to 9 |

The Battle Launcher has two controls:

- **Default** disables the limits, sets each count to its default, and enables every tracked material.
- **Reset All** disables all limits and sets every count to 1.

## Config Management

### Game Servers

A config now targets a list of game servers. The config appears in the Library tab of each selected server. If you select no server, the config appears only in the **Default** tab.

BetterFGO variants use the tab of their base server.

### Rescan

The Library can rescan the stored config files. A rescan adds new files, deletes entries for missing files, and reloads the remaining files. A file that FGA cannot read does not stop the rescan. FGA reports the failure.

Use a rescan after you change the files outside the app.

### Export, Import, and Copy

- **Export** writes the config as a `.pb` file.
- **Import** accepts `.pb` files, old JSON backups, and old `.fga` files.
- **Copy** creates a full copy of the config. The copy resets the usage count and the usage time.
- **View Raw Data** shows the config as JSON. Tap the copy icon to copy the JSON.

### Records

You cannot edit the Records section. FGA updates it after each battle session:

| Item | Meaning |
| ---- | ------- |
| **Usage Count** | How many times FGA used the config |
| **Total Usage Time** | The total battle time for the config |
| **Last Used** | When FGA last used the config. **Never** when FGA did not use it |

## Changed Behavior

| Change | Old behavior | New behavior |
| ------ | ------------ | ------------ |
| Material limit | One shared counter against all drops | One count for each material |
| Config name | `--` for a new config | A generated name such as `C-xxxxxx` |
| Party selection | `-1` for no party | No value for no party. The UI shows **Use existing** |
| Last-used time | Current time before first use | No time until the first use |
| BetterFGO servers | Separate server values | Base server values |
| Append skill level | Level 1 for an unused skill | Level 0 for an unused skill |
| Card priority tokens | Two-letter codes | Three-letter codes with explicit critical and normal tokens |
| Attack card token | Lowercase `n` | Uppercase `N` for new commands. Old commands still accept `n` |
| Cards without a rank | Dropped | Placed after the ranked cards |
| Critical percentage | Primary sort key | Tie-breaker after the priority index |
| Deleted selected config | Selection pointed at a missing config | FGA clears the selection |

The new commands that pick exact attack cards use the token `N`. The old unwrapped commands still accept the lowercase `n`.

## No Longer Available

- **Manual command editor.** Edit commands in the visual wave and turn editor.
- **One script and one card setup per config.** A config now holds several scripts and several rules.
- **Config-wide critical-star and servant-priority switches.** Both switches now belong to one wave and turn.
- **Config-wide material limit.** Each material has its own count. The material stepper in the Default Run Configuration panel is gone.
- **Single-server option.** Select one or more servers instead.
- **`With NP Mighty` brave chain.** The **Always** option replaces it.
- **Chain `None` cutoff entry.** Use the eye icon to hide a chain type.

## Check Your Configs After the Update

1. Open each migrated config and check the material counts.
2. Check the cards in each wave and turn. The migration copies the old global switches to every turn.
3. Check the active script and the active command-card rule.
4. Check the selected servers.
5. Check the support settings. See [Part 2](atlas-data-and-support-selection-since-pre-2614.md).
6. Run one quest before a long session.

## Related Documentation

- [Battle Config](../../battle-setup/config.md) - Config groups and settings
- [Script Maker](../../battle-setup/script-maker.md) - Visual script editor
- [Teams](../../battle-setup/teams.md) - Global teams and parties
- [Command Card Priority](../../battle-setup/card-priority.md) - Card rule editor
- [Materials](../../battle-setup/materials.md) - Per-material limits
- [Battle Launcher](../../battle-setup/launcher.md) - Run limits and start options
- [Chain Priority](../../scripts/in-battle/card-selection/chain-priority.md) - Ordered chain types
- [Custom Card Priority](../../scripts/in-battle/card-selection/custom-card-priority.md) - Exact card picks
- [Card Simulation](../../scripts/in-battle/card-selection/card-simulation.md) - Test a hand
- [Storm Pods](../../scripts/in-battle/resources/storm-pods.md) - Storm pod limits
- [Teapots](../../scripts/in-battle/resources/teapots.md) - Teapot limits
