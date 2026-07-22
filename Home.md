# Logical Investor App — User Guide

[Logical Investor](https://logicalinvestor.net) is a subscription service for investors who want clear, actionable guidance — without the confusion of mainstream financial media.
Subscribers get a monthly newsletter, a weekly video, and daily forum interactions with Sean Hyman each weekday during market hours.
If you're not yet a subscriber, you can learn more and sign up at [logicalinvestor.net](https://logicalinvestor.net).

The app gives subscribers mobile access to that content, and exists for two reasons.

**Alerts.** Email notifications are not always reliable, and monitoring email throughout the trading day isn't practical for everyone.
When something actionable is posted, you want to know immediately — on your phone or Apple Watch, without needing to check anything.
The app provides that through Apple Push Notifications, which are server-driven and arrive even when the app is not open.

**Easier browsing.** The app tracks which posts you have read, flags topics with new content, and shows a snippet of the latest post so you can often judge whether something is worth opening without visiting the site.
When you do need the full post, tapping it opens your browser with your login applied automatically.

---

## Getting Started

### Logging In

Open the app and enter your logicalinvestor.net username and password — the same credentials you use on the website — and tap **Log In**. Your credentials are never saved in the app; only a secure access token is stored in the device keychain, so you won't need to log in again unless you explicitly log out.

<img width="480" alt="Simulator Screenshot - login" src="https://github.com/user-attachments/assets/4f0c9de2-ccc0-4013-a260-be0151b5fec0" />

If you don't have an account, you can sign up on the web site by clicking the [Sign Up](https://logicalinvestor.net/product/monthly-newsletter/) link, which takes you to the LI website where you can subscribe.

---

## The Tabs

After logging in, you'll see tabs at the bottom of the screen — one for each content area you have enabled:

<img width="480" alt="" src="https://github.com/user-attachments/assets/e2275070-c0bb-40b4-9322-0e674a7520e2" />

| Tab | Content |
|-----|---------|
| **Members Area** | Main members newsletter feed |
| **Members Forum** | Logical Investor community forum |
| **Stock Insights** | Stock Insights forum (paid add-on) |
| **Options Insights** | Options Insights forum (paid add-on) |
| **Settings** | App preferences |

Stock Insights and Options Insights are hidden by default. To see them, go to **Settings** and enable the toggles — the tabs will appear immediately. If you enable a tab but aren't subscribed to that service, the tab shows "You don't have access to this feed" rather than any content.

When a tab has unread content, a red dot appears on it. Each tab also has a **Mark all read** button at the top — tap it to clear all unread indicators at once. This is especially handy when you first install and want to dismiss the historical backlog without reading everything.

### Which tab opens first

The app doesn't always open to the same tab. On launch, it returns to whichever tab you last viewed, as long as that tab still has unread content. Otherwise, it jumps to the first visible tab with unread content, checked in this order: Members Forum, Stock Insights, Options Insights, Members Area. If nothing has unread content, it returns to your last-viewed tab regardless; on a fresh install, with no tab history yet, it opens to Members Forum.

---

## Members Area

The Members Area shows the main newsletter posts in reverse chronological order — newest first. Each row shows the post title along with a snippet of the content, and the author and date.

<img width="480" alt="Simulator Screenshot - members area" src="https://github.com/user-attachments/assets/afa62768-f7f0-4a7a-9ff9-253d4f744469" />

A green **[new]** badge marks posts you haven't opened yet. Tap the **[new]** badge to mark a post read without opening it. Tap the post itself to open it in your browser — your login is applied automatically.

---

## Forums

The Members Forum, Stock Insights, and Options Insights tabs all work the same way. Content is organized by **topic** — an ongoing discussion about a specific subject, stock ticker, or trade idea. Topics are sorted by most recent activity, so active discussions always appear near the top.

<img width="480" alt="Simulator Screenshot - Forum with unread topics" src="https://github.com/user-attachments/assets/1daefc2e-64c3-4fad-8400-914e95058d93" />

### Hiding a topic

If a topic doesn't interest you, tap the **✕** button on the right side of its header row, then confirm by tapping **Silence**. The topic disappears from the list and will not reappear even as new posts are added to it.

Silencing a topic only affects what you see in the app — it does not change which push alerts you receive for that topic. Use the notification tier and author settings below to control alerts.

To restore a hidden topic, go to **Settings** and tap the forum name (e.g., **Members Forum**) to expand its preferences. Any topics you have silenced appear in a **Silenced Topics** list at the bottom of that section. Tap **Re-subscribe** next to a topic to bring it back.

<img width="480" alt="Simulator Screenshot - restore topic" src="restore-topic.png" />

### Browsing topics

Each topic shows its title and the date of its most recent post. When a topic has unread posts, a green **[new]** badge appears next to the title, and a snippet of the latest post is shown below it — so you can often tell at a glance whether a topic is worth opening.

Tap the **[new]** badge on a topic to mark all its posts read without expanding it. Tap anywhere else on the topic row to expand it and see individual posts.

<img width="480" alt="Simulator Screenshot - expanded topic" src="https://github.com/user-attachments/assets/0d31f7dc-67f7-43f8-964a-f97c91c0905f" />

### Reading posts

Expanded topics show individual posts with author, date, and a content snippet. Tap a post to open it in your browser with your login applied automatically.

Unread tracking is at the topic level. Tap the topic's **[new]** badge (on the header) to mark the entire topic read at once.

### Technical limitations

The app learns about topics by watching which ones appear in the most recent activity feed. That feed returns the 25 most recently updated posts across the entire forum. If a small number of topics have been very active, other topics may not appear at all until they receive new posts and float up. This is a limitation of how the site publishes its activity feed.

Notice in the forum screenshot above that only two topics are displayed — that's because all 25 of the most recent posts were in those two topics. As other topics receive new posts, they'll appear.

Once a topic is visible, expanding it fetches the 25 most recent posts specifically for that topic.

---

## Staying Current

The app refreshes content automatically in the background - both while you're using it and while it's closed.
Or, you can refresh the "current" forum tab by pulling down and releasing.
Because of the limitations of the RSS mechanism, it is impractical to try to report an accurate number of unread messages.
For this reason, the app shows a badge count of "1" if _any_ unread message exist.
When you have read all messages, the badge goes away.

<img width="64" alt="icon with badge" src="https://github.com/user-attachments/assets/a12873e9-92a4-46ee-9630-330f40273cc3" />
<img width="64" alt="icon without badge" src="https://github.com/user-attachments/assets/f57fc5f1-ac1d-4cc9-81fc-15c3a696066d" />

You can control how often the app checks for new content while you're using it in **Settings → Refresh Interval**. Shorter intervals mean fresher content but more frequent network activity, which can affect battery life.

---

## Notifications

One of the main purposes of this app is to notify you when _actionable_ new posts appear.
What each user considers "actionable" can be subjective,
so the app lets you choose how broad or narrow your alerts should be.

When the app first runs, it will ask you to allow notifications. If you don't allow, you will not receive any alerts (you can change this later in iOS Settings). Once allowed, the app registers your device with our notification server, which polls logicalinvestor.net on your behalf. When a post matches your chosen tier, an Apple Push Notification (APN) is sent to that device. The app does not need to be running to receive it — and if your iPhone is locked, iOS will mirror the alert to your paired Apple Watch.

### Alert Tiers

Choose a tier in **Settings → Notifications**. Each tier matches everything the tier before it does, plus one more thing.

| Tier | What triggers an alert |
|------|------------------------|
| **Members** | Members Area posts only. |
| **Actionable** | Members Area, plus a forum post from Sean Hyman that reads as a buy/sell recommendation (and, for Stock/Options Insights, whose topic title starts with `*`). This is the default. |
| **Length** | Everything **Actionable** matches, plus any post at or above a length you choose, from an author on your own whitelist. |

There is no separate "off" tier. To stop all alerts, deny (or later revoke) the notification permission in iOS Settings, or log out.

Hiding an optional forum (Stock Insights, Options Insights) in Settings also stops push alerts for it.

<img width="480" alt="Simulator Screenshot - Settings overview with Actionable tier selected" src="settings-overview.png" />

#### Members

The narrowest tier: alerts on Members Area posts only. No forum or topic post ever triggers an alert under this tier, regardless of author or content. Nothing to configure.

#### Actionable

Adds forum posts that read as an actual buy/sell recommendation from Sean Hyman (for Stock Insights and Options Insights, the topic title must also start with `*`). This is the default tier.

These matching rules are fixed — nothing here is user-configurable.

> [!NOTE]
> The **Actionable** tier's matching rules are tuned heuristically and will be refined over time as real-world data is collected.

#### Length

Adds any post at or above a length you choose, from an author on your own whitelist — on top of everything **Actionable** already matches. Selecting this tier reveals two controls unique to it:

- **Minimum content length** — a slider from 0 (any length) up to 500 characters. Filters out short "Thanks" / "Good job" style replies.
- **Author whitelist** — a list of names. Only posts from a listed author (case-insensitive, substring match — "sean" matches "Sean Hyman") count toward this tier. An empty list matches every author.

These are the only user-configurable filters — the **Actionable** tier's rules above are fixed and cannot be edited.

Changes to the tier, minimum length, or author list take effect when you tap **Apply**, not as you drag the slider or type.

<img width="480" alt="Simulator Screenshot - Length tier with min length, author whitelist, and Apply button" src="settings-length-apply.png" />

#### Adding Authors Quickly

Long-press any post or topic preview and choose **Add author to alerts** to add that post's author directly to your **Length** tier whitelist, without opening Settings. This takes effect immediately — no need to tap Apply.

<img width="480" alt="Simulator Screenshot - long-press menu showing Add author to alerts" src="long-press-menu.png" />

### Alert Latency

Most forum posts occur in the pre-market to early afternoon.
Later in the afternoon until market close there tends to be fewer posts.
Outside of market hours, it is unlikely that you need an alert from the forum.

The server polls the forum on a market-aware schedule:
- Every **5 minutes** during trading hours (9:15 AM – 2:00 PM ET, weekdays)
- Every **15 minutes** during the late-day window (2:00 PM – 4:15 PM ET, weekdays)
- Every **60 minutes** overnight and on weekends

---

## Settings

| Setting | What it does |
|---------|-------------|
| **Hide snippets on read items** | Once a post is marked read, hide its content preview and show only the title. |
| **Refresh Interval** | See [Staying Current](#staying-current). |
| **Stock Insights / Options Insights** | See [The Tabs](#the-tabs). |
| **Members Forum / Stock Insights / Options Insights** (expandable) | See [Hiding a topic](#hiding-a-topic). |
| **Notifications** | See [Notifications](#notifications). |
| **Log Out** | Signs you out and returns to the login screen. |

<img width="480" alt="Simulator Screenshot - Settings overview" src="settings-overview.png" />

---

## Cross-Device Sync (iOS)

On iOS, the app syncs your read state and preferences across your Apple devices via iCloud. If you use the app on both an iPhone and an iPad signed into the same Apple ID, your unread counts and settings will stay in sync automatically.

Your login credentials are **not** synced — you'll log in separately on each device.

---

## Troubleshooting

**I'm not receiving notifications.**
Check that notifications are allowed in iOS Settings for the app.
If you are receiving some alerts but missing others, the **Actionable** tier filters out content that doesn't read as a recommendation by design; switch to **Length** with a low or zero minimum length if you want every post from an author, regardless of content.

**I'm getting too many notifications.**
An empty author list (Length tier) matches all authors — add specific names to narrow it down.
Silencing a topic does not stop push alerts for it — only the tier and author whitelist you've set control that.

**Notifications are delayed.**  
Delivery timing follows the server's market-aware poll schedule (see [Alert Latency](#alert-latency)).

---

## Privacy

The app communicates only with logicalinvestor.net. No data is sent to any third party.

Your username and password are used once — to log in — and are never stored on the device. After a successful login, the app retrieves a personal access token that identifies your account to the site's content feeds. This token is stored in the device's encrypted keychain and is used for all subsequent content requests. You can view your personal access token at any time by visiting [logicalinvestor.net/my-feed-url](https://logicalinvestor.net/my-feed-url) while logged in.

See the full [Privacy Policy](Privacy-Policy) for details.
