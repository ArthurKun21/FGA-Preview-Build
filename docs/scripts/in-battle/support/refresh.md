---
title: Support List Refresh
description: Set the swipe and refresh limits. Check when FGA changes class, reloads the list, or tries the fallback mode.
tags:
    - support
    - refresh
    - battle
---

# Support List Refresh

FGA searches the visible support entries first. A swipe reveals more entries in the same list.
A refresh requests another list from the game.

## Set the search limits

1. Open **Settings → Fine-tune → Fine-tune**.
2. Select **Support**.
3. Set **Swipes per Update**.
4. Set **Max Updates**.

| Setting | Default | Range | Effect of zero |
| --- | ---: | ---: | --- |
| **Swipes per Update** | 10 | 0–35 | FGA checks the visible entries without scrolling. |
| **Max Updates** | 25 | 0–50 | FGA searches the initial list without a refresh. |

For a quick test, set both values to zero. Check the [fallback mode](selection-modes.md) first.
**First** can select a support that does not meet your preferred requirements.

## Search order

1. FGA waits for the support list to load.
2. It selects the [configured class](class-picker.md) when necessary.
3. It checks the visible entries. If a support matches, FGA selects it.
4. If more entries are available, FGA scrolls up to the swipe limit.
5. With **Also check the All class** on, FGA tries **All** before it refreshes. The swipe count starts again.
6. If the refresh limit permits another update, FGA refreshes the list and repeats the search.
7. When the search ends without a match, FGA scrolls to the top and tries the fallback.

An empty list or a missing scrollbar can cause an earlier refresh.
This still counts toward **Max Updates**. If you leave the support screen, FGA ends the search for that screen.

## Refresh timing

If the refresh button is unavailable, FGA checks it at one-second intervals for up to 10 seconds.
It then waits another half second before the refresh attempt.
FGA waits for the game dialogs to close and the new list to load.
It selects the configured class again.

## Troubleshooting

- **FGA refreshes too soon:** Check the swipe limit and the scrollbar. Check the active class tab.
- **FGA searches too long:** Reduce **Max Updates**. Review the servant, CE, and friend requirements.
- **FGA waits for you:** Check whether the config uses **Manual** as its primary or fallback mode.
- **A swipe misses entries:** Review **Swipe duration** and **Swipe Multiplier** in [Fine-tune](../../../app/fine-tune.md).

See [Preferred Support](../../../battle-setup/support.md) to change the search criteria.
