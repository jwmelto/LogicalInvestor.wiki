# LogicalInvestor App — User Guide

The LogicalInvestor app gives you access to the Members Area and forum content from logicalinvestor.net, directly on your iPhone or Android device.

---

## Getting Started

### Logging In

Open the app and enter your logicalinvestor.net username and password. These are the same credentials you use on the website. Tap **Log In**.

The app stores your session securely in the device keychain. You will not need to log in again unless you explicitly log out.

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

Stock Insights and Options Insights are hidden by default. To see them, go to **Settings** and enable the toggles — the tabs will appear immediately. If you enable a tab but aren't subscribed to that service, it will be empty.

When a tab has unread content, a red dot appears on it. Each tab also has a **Mark all read** button at the top — tap it to clear all unread indicators at once. This is especially handy when you first install and want to dismiss the historical backlog without reading everything.

---

## Members Area

The app opens to the Members Area by default. It shows the main newsletter posts in reverse chronological order — newest first. Each row shows the post title along with a snippet of the content, and the author and date.

<img width="480" alt="Simulator Screenshot - members area" src="https://github.com/user-attachments/assets/afa62768-f7f0-4a7a-9ff9-253d4f744469" />

A green **[new]** badge marks posts you haven't opened yet. Tap the **[new]** badge to mark a post read without opening it. Tap the post itself to open it in your browser — your login is applied automatically.

---

## Forums

The Members Forum, Stock Insights, and Options Insights tabs all work the same way. Content is organized by **topic** — an ongoing discussion about a specific subject, stock ticker, or trade idea. Topics are sorted by most recent activity, so active discussions always appear near the top.

<img width="480" alt="Simulator Screenshot - Forum with unread topics" src="https://github.com/user-attachments/assets/1daefc2e-64c3-4fad-8400-914e95058d93" />

### Browsing topics

Each topic shows its title and the date of its most recent post. When a topic has unread posts, a green **[new]** badge appears next to the title, and a snippet of the latest post is shown below it — so you can often tell at a glance whether a topic is worth opening.

Tap the **[new]** badge on a topic to mark all its posts read without expanding it. Tap anywhere else on the topic row to expand it and see individual posts.

<img width="480" alt="Simulator Screenshot - expanded topic" src="https://github.com/user-attachments/assets/0d31f7dc-67f7-43f8-964a-f97c91c0905f" />

### Hiding a topic

If a topic doesn't interest you, tap the **✕** button on the right side of its header row. The topic disappears immediately and will not reappear even as new posts are added to it.

> *Screenshot needed: forum topic row with ✕ button visible on the right*

To restore a hidden topic, go to **Settings** and tap the forum name (e.g., **Members Forum**) to expand its preferences. Any topics you have silenced appear in a **Silenced Topics** list at the bottom of that section. Tap **Re-subscribe** next to a topic to bring it back.

> *Screenshot needed: Settings → Members Forum expanded, showing Silenced Topics list with Re-subscribe buttons*

### Reading posts

Expanded topics show individual posts with author, date, and a content snippet. Tap a post to open it in your browser with your login applied automatically.

Unread state is tracked at the topic level, not the individual post level. Once you've marked a topic read — or tapped its **[new]** badge — the whole topic is considered read. There are no per-post **[new]** badges inside an expanded topic.

### Technical limitations

The app learns about topics by watching which ones appear in the most recent activity feed. That feed returns the 25 most recently updated posts across the entire forum. If a small number of topics have been very active, other topics may not appear at all until they receive new posts and float up. This is a limitation of how the site publishes its activity feed.

Notice in the forum screenshot above that only two topics are displayed — that's because all 25 of the most recent posts were in those two topics. As other topics receive new posts, they'll appear.

Once a topic is visible, expanding it fetches the 25 most recent posts specifically for that topic.

---

## Staying Current

### Automatic Refresh

The app refreshes content automatically in the background — both while you're using it and while it's closed. When you return to the app, badge counts are already up to date.

You can control how often the foreground refresh fires in **Settings → Refresh Interval**.

### Pull to Refresh

Swipe down on any tab to force an immediate refresh.

---

## Notifications

The app can alert you when actionable new posts appear — new picks, entry and exit signals, averaging-down triggers — even when the app is closed. Two independent mechanisms work together to deliver these alerts.

### How notifications are delivered

#### Push notifications (server-driven)

A server checks the feeds on a schedule and sends alerts directly to your device via Apple Push Notification Service (APNs). This does **not** require the app to be running.

The server polls on a market-aware schedule:
- Every **5 minutes** during trading hours (9:15 AM – 2:00 PM ET, weekdays)
- Every **15 minutes** during the late-day window (2:00 PM – 4:15 PM ET, weekdays)
- Every **60 minutes** overnight and on weekends

Push notifications are the most reliable delivery path during market hours.

> *Screenshot needed: push notification banner arriving on lock screen or notification center*

**Technical limitations of push:**
- You will not see a notification banner if the app is open in the foreground — iOS suppresses banners for the currently active app. The post will still appear when you view the feed.
- Push delivery depends on an active internet connection at the time the alert is sent.

#### Background refresh notifications (device-driven)

Separately, the app registers a background task with iOS. When iOS decides to wake the app in the background, it fetches the latest feeds and fires local notifications for any new posts that pass your filters.

**Technical limitations of background refresh:**
- **Apple controls the schedule.** The app requests a refresh interval, but iOS decides when to actually run it — and may delay it by hours based on battery, usage patterns, and other factors. This is a platform constraint with no workaround.
- **Low Power Mode disables background refresh entirely.** When your device is in Low Power Mode, iOS suspends background app activity.
- **Infrequently-used apps get deprioritized.** iOS learns your usage patterns. If you rarely open the app, iOS may run its background task less often or not at all.

#### How they work together

Push covers the period when the server is actively polling (primarily trading hours). Background refresh acts as a safety net — it catches posts the server may not have pushed, updates badge counts while the app is closed, and keeps the app current during off-hours. Between the two mechanisms, you should receive timely alerts for actionable content under normal conditions.

---

### Push Notification Level

When you enable notifications, you choose how aggressively the server sends push alerts. This setting controls the **push** path only; background refresh always applies your author and content filters regardless.

| Level | What triggers a push |
|-------|---------------------|
| **Minimal** | Members Area (newsletter) posts only. Forum posts are never pushed. Best for subscribers who only want the highest-signal alerts. |
| **Standard** | Members Area always; forum posts only when they pass all content filters (see below). This is the default. |
| **All** | Members Area always; every post from the author whitelist, regardless of length or content. |

> *Screenshot needed: Settings → Notifications screen showing the push level selector (Minimal / Standard / All)*

---

### Content Filters

Content filters apply to **Standard** level push notifications and to all background refresh notifications. A post must pass **all three** to trigger an alert.

**1. Author filter**
Notify only when specific authors post. Add a name to the list; matching is partial and case-insensitive (e.g., "Sean" matches "Sean Hyman"). If the list is empty, all authors pass this filter.

**2. Minimum content length**
Skip very short posts — brief replies, acknowledgments, one-liners. The slider sets the minimum number of characters a post must contain (default: 200). This filters out noise without requiring you to read the content.

**3. Action signal** *(Standard level only)*
Even a long post doesn't trigger an alert unless it contains recognizable trade action language. The app looks for patterns like:
- New pick announcements
- Tranche entry prices ("1st Tranche: $210")
- Buy or entry instructions with a specific price
- Sell commands ("sell half", "selling half of your position")
- Averaging-down triggers
- Urgency markers ("IMMEDIATELY")

Purely educational posts, emotional coaching, market philosophy, and status updates — even lengthy ones — do not trigger alerts under this filter.

> These patterns are tuned heuristically and will be refined over time as real-world data is collected.

> *Screenshot needed: Settings → Notifications screen showing author whitelist and minimum length slider*

---

### Adding Authors Quickly

Long-press any post or topic preview to see a menu with two options:

- **Add author to alerts** — adds that post's author directly to your notification whitelist without typing.
- **Report: missed alert** — opens a pre-filled email to report a post that should have triggered a notification but didn't. The email includes the post title, author, link, and the excerpt the app actually filtered on, so the alert criteria can be reviewed and tuned.

> *Screenshot needed: long-press menu on a post showing "Add author to alerts" and "Report: missed alert" options*

---

## Settings

| Setting | What it does |
|---------|-------------|
| **Refresh Interval** | How often the app checks for new content while you're using it (default: 30 minutes) |
| **Stock Insights / Options Insights** | Show or hide these tabs |
| **Members Forum / Stock Insights / Options Insights** (expandable) | Tap a forum name to expand its preferences, including the **Silenced Topics** list for that forum |
| **Notifications** | Enable/disable alerts, set push level (Minimal / Standard / All), configure author whitelist and minimum content length |
| **Log Out** | Signs you out and returns to the login screen |

> *Screenshot needed: Settings screen overview*

---

## Cross-Device Sync (iOS)

On iOS, the app syncs your read state and preferences across your Apple devices via iCloud. If you use the app on both an iPhone and an iPad signed into the same Apple ID, your unread counts and settings will stay in sync automatically.

Your login credentials are **not** synced — you'll log in separately on each device.

---

## Troubleshooting

**The app shows old content.**  
Pull down to refresh. If feeds still don't update, check your internet connection.

**Stock Insights or Options Insights shows no posts.**  
These feeds are only populated if your logicalinvestor.net account includes that subscription. If your subscription is active but posts don't appear, log out and log back in to refresh your session.

**I'm not receiving notifications.**  
Check that notifications are enabled both in **Settings → Notifications** and in the iOS/Android system Settings for the app. Also confirm you have at least one author in the whitelist — without a filter, no notifications fire. If you are receiving some but missing others, review the Action Signal filter criteria above; substantive but non-actionable posts are intentionally filtered out at Standard level.

**Notifications are delayed.**  
Background refresh timing is controlled by iOS, not the app. For the most timely alerts, ensure push notifications are enabled (Standard or All level) — these are server-driven and not subject to iOS scheduling constraints.

**I want to log in with a different account.**  
Go to **Settings → Log Out**, then log in with the new credentials.

---

## Privacy

The app communicates only with logicalinvestor.net. No data is sent to any third party.

Your username and password are used once — to log in — and are never stored on the device. After a successful login, the app retrieves a personal access token that identifies your account to the site's content feeds. This token is stored in the device's encrypted keychain and is used for all subsequent content requests. You can view your personal access token at any time by visiting [logicalinvestor.net/my-feed-url](https://logicalinvestor.net/my-feed-url) while logged in.
