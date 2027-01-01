---
title: Discord Notifications
description: Send FGA script notifications to Discord. Test a webhook and select a channel for each game server and script.
tags:
    - app
    - settings
    - discord
    - notifications
---

# Discord Notifications

FGA can send script notifications to a Discord channel from Android or Desktop.
For example, FGA can send a message when a Craft Essence (CE) drops.

A Discord webhook lets FGA send messages to a channel. Each webhook has a URL.

> [!WARNING]
> Keep the webhook URL private. Anyone with the URL can send messages to the channel.
> Do not include the URL in screenshots or problem reports.

## Configure and test the default webhook

FGA uses the default webhook for all game servers and scripts unless you select a different webhook.
FGA encrypts each URL on your device and hides it in the editor.

1. In Discord, select the channel for your notifications.
2. Open **Channel Settings → Integrations → Webhooks**.
3. Create a webhook or select an existing webhook.
4. Select **Copy Webhook URL**.
5. In FGA, open **Settings → Notifications**.
6. Select **Default webhook**.
7. Paste the complete URL into **Discord webhook URL**.
8. Select **Save**.
9. Select **Send test notification**.
10. Check the Discord channel for the message **This is a test notification from FGA.**

You can send a test when automatic notifications are off. The test does not enable automatic notifications.

## Enable automatic notifications

Automatic notifications are off by default. In **Settings → Notifications**, turn on **Discord notifications**.
FGA enables **Battle** for all game servers, including [Better FGO](#better-fgo-settings).
If you saved a default webhook, you can receive Battle notifications immediately.

To change which scripts send notifications, open **Servers and scripts** and select a game server.
You can turn off notifications for that server or change the switch beside each script.

FGA does not send Discord notifications for Play Button Detection or Support Image Maker.

To pause all automatic Discord notifications, disable **Discord notifications**.
Each time you turn it back on, FGA enables every server and **Battle** again, even if you turned them off
individually. FGA keeps your other script selections, webhook URLs and server links.

## Select a webhook for a script

The **Default webhook** row in [Settings](settings.md) opens the same editor as **Battle** on the NA server.
To change the default URL, paste a new URL into this editor. Select **Save**.

1. Open **Settings → Notifications → Servers and scripts**.
2. Select the game server.
3. Select the script name to open the editor. The switch beside the name controls automatic notifications.
4. Use the table to select a webhook.

| Option | Instructions |
| --- | --- |
| **Default webhook** | Select **Reset to default** to use the NA Battle webhook again. |
| **Custom webhook** | Paste the webhook URL for the channel. Select **Save**. |
| **Use another webhook** | Select a script that has a custom webhook. Select **Save**. |

**Use another webhook** appears only when another script has a custom URL that you can use.
To check the destination, select **Test** beside the script. Check that the correct channel receives the message.

### Example: Use one channel for battles and another for lotteries

| Game server | Script | Webhook | Discord channel |
| --- | --- | --- | --- |
| NA | Battle | Default | `#farming` |
| JP | Battle | Default | `#farming` |
| JP | Lottery | Custom | `#lottery` |
| KR | Lottery | **Use another webhook → JP · Lottery** | `#lottery` |

If you disable notifications for JP Lottery, KR Lottery can still use its webhook.
If you replace the URL for JP Lottery, both scripts use the new URL.

If you select **Reset to default** for JP Lottery, both scripts use the NA Battle webhook.
If you did not configure the default webhook, neither script sends notifications.

## Remove the default webhook

If you remove the default URL from FGA, all scripts that use it stop sending Discord notifications.

1. Open **Settings → Notifications → Default webhook**.
2. Select **Remove**.
3. Select **Remove** again.

## Better FGO settings

By default, **NA (Better FGO)** uses the NA settings. **JP (Better FGO)** uses the JP settings.
To change the settings for both versions, select **Edit NA settings** or **Edit JP settings**.

To use separate settings for Better FGO:

1. Open **Settings → Notifications → Servers and scripts**.
2. Select **NA (Better FGO)** or **JP (Better FGO)**.
3. Disable **Use NA settings** or **Use JP settings**.
4. Select the scripts and webhooks for that server.

If you link the servers again, FGA keeps the separate URLs.
FGA pauses notifications for other scripts that use those URLs.
To resume notifications, unlink the Better FGO server or select another webhook for each affected script.

## Read a notification

Test messages and automatic notifications use the sender name **FGA** and the FGA icon.
The title shows the script and the game server that ran it, even when the script uses another webhook.
Discord shows the event time in your time zone and the time since the event.

> **FGA | Battle - NA (Better FGO)**
>
> January 1, 2027 10:30 AM · 2 minutes ago
>
> CE Dropped!

## Troubleshooting

| Problem | Corrective action |
| --- | --- |
| FGA rejects the URL. | Select **Copy Webhook URL** in Discord. Paste the complete URL into FGA. |
| **Send test notification** is unavailable. | Save a valid default webhook URL. |
| The test fails. | Check your internet connection. Check that the webhook still exists in Discord. |
| The test succeeds, but automatic notifications do not arrive. | Check the switches for **Discord notifications**, the game server, and the script. |
| FGA cannot read the settings. | Select **Retry**. Automatic notifications may still be on. |
| FGA cannot read a saved URL after a device restore. | Enter the URL again for the server and script that FGA shows. |
| FGA cannot open the Discord encryption key. | Select **Retry**. If the problem continues, read the warning below before you select **Reset**. |

> [!WARNING]
> A key reset disables automatic notifications. You must enter each webhook URL again.
> FGA keeps your server and script selections.
