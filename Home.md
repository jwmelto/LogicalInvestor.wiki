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

## The Feeds

After logging in, you'll see tabs at the bottom of the screen — one for each content area you have enabled:

<img width="480" alt="" src="https://github.com/user-attachments/assets/e2275070-c0bb-40b4-9322-0e674a7520e2" />

| Tab | Content |
|-----|---------|
| **Members Area** | Main members newsletter feed |
| **Members Forum** | Logical Investor forum |
| **Stock Insights** | Stock Insights forum (paid add-on) |
| **Options Insights** | Options Insights forum (paid add-on) |
| **Settings** | App preferences |

Paid services are manually enabled from the Settings tab. If you haven't enabled Stock Insights or Options Insights, those tabs won't appear. If you aren't subscribed to those services, even if the tabs appear, they will be empty.

When a tab has unread content, it will have a red "badge" indicating this. Be aware that the determination of unread content is hit-or-miss, for very good technical reasons. You may have a tab that doesn't show the badge, but when you select that tab it suddenly does.

### Members Area

The app opens to the Members Area tab by default. This is a flat list of posts from the main newsletter feed, newest first. Each row shows the post title, author, and date.

<img width="480" alt="Simulator Screenshot - members area" src="https://github.com/user-attachments/assets/afa62768-f7f0-4a7a-9ff9-253d4f744469" />

### Technical limitations

The underlying RSS feed (the notification of activity) returns the 25 most recently updated items. These items are used to initially populate your display. If a single topic has been very active (as happens some times), your list of topics may be a significant subset of the topics visible on the web site. As topics are posted to, they will percolate to the top. In general, you will never see all the content that is available on the web site, but you will be able to keep up with current activity.

Notice in the above screenshot that only two topics are displayed. That is because the 25 most recent posts on that forum were in those two topics (exclusively). 

Once a topic is visible, expanding it will fetch the 25 most recent posts for **that topic**. 

---

## Reading Posts

Each unread forum post (or all Members Area posts) display a snippet of the content. This may be sufficient, or you can tap the post to open it. The post loads in a web browser with your authentication applied automatically.

Forums are organized in two manners:
- **Flat feeds** : each post appears at the top level of the tab. The **Members Area** tab is organized this way.
- **Threaded feeds** : each post is grouped with other pots associated with the same _topic_. 

Threaded feeds are grouped in collapsible **topics**. If all the posts in the topic have been read, nothing will be displayed below the (collapsed) topic. If you tap on the topic header, it will expand and fetch the RSS feed for just that topic.

### Unread Badges

A green **[new]** badge marks posts you haven't read yet. The tab bar also shows a red dot on any tab has unread content.

### Mark All Read

Each feed has a **Mark all read** button in the header. Tap it to clear all unread badges in that feed at once. This is useful when you first install the app and want to dismiss the historical backlog.

### Navigation 

- **Flat feeds** (Members Area): tap the **[new]** badge next to a post to mark it read *without* opening it.
- **Forum feeds** (Members Forum, Stock/Options Insights): posts are grouped by topic. Tap the **[new]** badge on a topic to mark all posts in that topic as read.

<img width="480" height="2796" alt="Simulator Screenshot - Forum with unread topics" src="https://github.com/user-attachments/assets/1daefc2e-64c3-4fad-8400-914e95058d93" />

---

## Forum Topics

Forum tabs organize content by topic (e.g., a thread about a specific stock ticker). Topics are sorted by most recent activity, so active discussions float to the top.

- Tap a topic to expand it and see its posts.
- A preview snippet of the latest post appears below the topic title when there are unread posts.
- Tap the topic's **[new]** badge to mark all posts in that topic as read without opening them.

> *Screenshot needed: expanded topic showing posts with [new] badges and preview snippet*

---

## Staying Current

### Automatic Refresh

The app refreshes feeds automatically in the background — both while you're using it and while it's closed. When you return to the app, badge counts are already up to date.

You can control how often the foreground refresh fires in **Settings → Refresh Interval**.

### Pull to Refresh

Swipe down on any feed to force an immediate refresh.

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
- **Background refresh does not run in the iOS Simulator** — physical device only.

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
| **Stock Insights / Options Insights** | Show or hide these tabs if you have access but don't want them cluttering the tab bar |
| **Notifications** | Enable/disable alerts, set push level (Minimal / Standard / All), configure author whitelist and minimum content length |
| **Log Out** | Signs you out and returns to the login screen |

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

The app communicates only with logicalinvestor.net. No data is sent to any third party. Your credentials are stored in the device's encrypted keychain and are never transmitted except to the logicalinvestor.net login endpoint.
