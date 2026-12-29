---
title: Withdrawal
description: Choose whether FGA withdraws automatically or stops at the withdrawal prompt.
tags:
    - battle
    - withdraw
---

# Withdrawal

FGA checks for the **Withdraw** button after a defeat.
The **Enable Withdraw** setting applies to all battle configs.

> [!WARNING]
> Automatic withdrawal ends the current battle without a second decision from you.
> Disable this option if you want to choose whether to continue.

## Set the response to defeat

1. Open **Settings → Battle**.
2. Find **Enable Withdraw**.
3. Choose the response you want.

| Setting | Result |
| --- | --- |
| Off | FGA stops with **Withdraw Disabled**. The game prompt stays open. |
| On | FGA selects **Withdraw**, accepts the withdrawal, and closes the message. It adds one to the withdrawal count. |

After automatic withdrawal, the script can continue if the game returns to a screen that FGA recognizes.
Check the withdrawal count in the [session statistics](auto-battle-exit-reasons.md).

## Continue manually

If FGA stopped, review the available choices and their cost in the game.
Choose whether to withdraw or revive the party. Start a new script only when the game is ready.
Check the [start point](../../../battle-setup/script-maker.md#set-the-start-point) if you continue a battle.

The [Command Spells](../skill-system/skill-execution.md#command-spells) in Script Maker restore HP or charge a Noble Phantasm.
FGA does not use them to revive the party after defeat.
