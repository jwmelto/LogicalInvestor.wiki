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

### Hiding a topic

If a topic doesn't interest you, tap the **✕** button on the right side of its header row. The topic disappears immediately and will not reappear even as new posts are added to it.

To restore a hidden topic, go to **Settings** and tap the forum name (e.g., **Members Forum**) to expand its preferences. Any topics you have silenced appear in a **Silenced Topics** list at the bottom of that section. Tap **Re-subscribe** next to a topic to bring it back.

<img width="480" alt="Simulator Screenshot - restore topic" src="https://github.com/user-attachments/assets/3ca80cc7-771e-4f47-93fa-5b11de945845" />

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

You can control how often the app checks for new content while you're using it in **Settings → Refresh Interval**.

---

## Notifications

One of the main purposes of this app is to notify you when _actionable_ new posts appear.
What each user considers "actionable" can be subjective,
so the app provides independent alerting mechanisms that work together to keep you aware of the content you consider important.

### Push notifications (server-driven)

Push notifications use the Apple Push Notification (APN) service to deliver notifications to all your Apple devices.
When the app first runs, it will ask you to allow push notifications.
If you don't allow, you will get no push notifications.
You can change this later in the iOS Settings.

A nice feature of the APN is that if your iPhone is locked, the alert will be delivered to your connected Apple Watch.
This does **not** require the app to be running.

#### Push Notification Level

When you enable notifications, you choose how aggressively the server sends push alerts.
This setting controls the **push** path only.

| Level | What triggers a push |
|-------|---------------------|
| **All Sean** | Members Area always; every post from Sean in any forum or topic, regardless of content. |
| **Standard** | Members Area always; forum posts from Sean that contain actionable content; starred SI/OI topics only. This is the default. |
| **Minimal** | Members Area posts only. Forum posts are never pushed. |
| **None** | No push notifications. |

> *Screenshot needed: Settings → Notifications screen showing the push level selector (Minimal / Standard / All)*

#### Content Filters

Content filters are applied at the server to provide selected push notifications at the **Standard** level.
Although the server filter parameters are configurable, they are not exposed to users.
There is no way for a user to change them.
A post must pass **all** filters to trigger an alert.

1. **Forum/Topic Filter**:
  Content from the "Members Area" always passes this filter.
  For **Standard** alerts, the "Members Forum" and _starred_ SI or OI topics also pass this filter.
  For **All** alerts, any forum/topic passes this filter.
2. **Author Filter**:
  For push notifications, the author must match (case-insensitive) the author filter.
  This defaults to "sean hyman".
3. **Actionable Filter**:
  (only applies to **Standard** alerts)
  Post content must match specific rules designed to identify buy/sell recommendations.
  These rules will exclude most of the "other" forum content, such as price updates,
  broader educational content, or "social media" type posts.

> [!NOTE]
> These patterns are tuned heuristically and will be refined over time as real-world data is collected.

#### Push Notification Latency

Push notifications operate based on an observed activity trend.
Most forum posts occur in the pre-market to early afternoon.
Later in the afternoon until market close there tends to be fewer posts.
Outside of market hours, it is unlikely that you need a push notification from the forum.

The server polls the forum on a market-aware schedule:
- Every **5 minutes** during trading hours (9:15 AM – 2:00 PM ET, weekdays)
- Every **15 minutes** during the late-day window (2:00 PM – 4:15 PM ET, weekdays)
- Every **60 minutes** overnight and on weekends

> [!IMPORTANT]
> - You will not see a notification banner if the app is open in the foreground.
>   iOS suppresses banners for the currently active app.
>   The post will still appear when you view the feed.
> - Push delivery depends on an active internet connection at the time the alert is sent.

### Background refresh notifications (device-driven)

Separately, the app registers a background task with iOS.
This task runs (approximately) on an interval specified in the settings.
When new content is fetched, it is compared to the (local) filters.
Any posts that pass these filters will generate a local alert.

> [!IMPORTANT]
> - **Apple controls the schedule**.
>   The app requests a refresh interval, but iOS decides when to actually run it,
>   and may delay it by hours based on battery, usage patterns, and other factors.
>   This is a platform constraint with no workaround.
> - **Low Power Mode disables background refresh entirely**.
>   When your device is in Low Power Mode, iOS suspends background app activity.
> - **Infrequently-used apps get deprioritized**.
>   iOS learns your usage patterns.
>   If you rarely open the app, iOS may run its background task less often or not at all.

#### Content Filters

Background alerts use a different set of filter criteria that is completely under user control.
- **Enabled**: if background alerts are not enabled, none will be generated.
- **Author List**:
  In the preferences is a list of authors to alert on.
  The list defaults to **"sean"**.
  This will match "Sean Hyman" (but would also match "Sean Smith").
  Users may manually add to this list, or long-press on a post preview to add an author to the filter list.
  If the list is empty, it matches any author.
- **Post Length**:
  A minimum post length can be configured using the slider in the settings.
  A length of 0 passes any post.
  This filter allows suppression of alerts on "Thanks", "You're welcome", or "Good Job" type posts.
- **Server Would Send**:
  While not 100% accurate, this filter approximates whether a push notification should have been sent for the post.
  If the post matches the (presumed) server criteria, it won't generate another local alert.

> *Screenshot needed: Settings → Notifications screen showing author whitelist and minimum length slider*

#### Adding Authors Quickly

Long-press any post or topic preview to see a menu with two options:

- **Add author to alerts**:
  adds that post's author directly to your notification whitelist without typing.
- **Report: missed alert**:
  opens a pre-filled email to the developer to report a post that should have triggered a notification but didn't.
  The email includes the post title, author, link, and the excerpt the app actually filtered on,
  so the alert criteria can be reviewed and tuned.

> *Screenshot needed: long-press menu on a post showing "Add author to alerts" and "Report: missed alert" options*

### How they work together

Push alerts are designed to ensure delivery of the most important alerts.
Background alerts fill in any gaps, but are less reliable.
Bear in mind that what should be alerted is **very** subjective.
Some users want to be alerted ONLY on posts that require their immediate attention.
Other users may want alerts whenever Sean posts,
or may want to follow other authors as well.

The push notifications are intentionally limited.
By definition, they are "one size fits all" in implementation (but you have 3 "sizes" to choose from).
Background alerts let each user be as verbose as they like.

---

## Settings

| Setting | What it does |
|---------|-------------|
| **Refresh Interval** | How often the app checks for new content while you're using it (default: 30 minutes). Shorter intervals can negatively affect battery life. |
| **Stock Insights / Options Insights** | Show or hide these optional tabs. |
| **Members Forum / Stock Insights / Options Insights** (expandable) | Tap a forum name to expand its preferences, including the **Silenced Topics** list for that forum. |
| **Notifications** | Push notification level (All Sean / Standard / Minimal / None) and local notification settings (enable/disable, author list, minimum content length). See the [Notifications](#notifications) section for details. |
| **Log Out** | Signs you out and returns to the login screen. |

> *Screenshot needed: Settings screen overview*

---

## Cross-Device Sync (iOS)

On iOS, the app syncs your read state and preferences across your Apple devices via iCloud. If you use the app on both an iPhone and an iPad signed into the same Apple ID, your unread counts and settings will stay in sync automatically.

Your login credentials are **not** synced — you'll log in separately on each device.

---

## Troubleshooting

**I'm not receiving notifications.**
Check that push notifications are allowed in iOS Settings for the app, and that the in-app push level is not set to **None**.
For local notifications, confirm they are enabled in **Settings → Notifications**.
Note that an empty author list matches all authors — if you want to filter by author, add at least one name.
If you are receiving some push alerts but missing others, the Standard level filters out non-actionable content by design; switch to **All Sean** if you want every post from Sean regardless of content.

**Notifications are delayed.**  
Background refresh timing is controlled by iOS, not the app. For the most timely alerts, ensure push notifications are enabled (Standard or All level) — these are server-driven and not subject to iOS scheduling constraints.

---

## Privacy

The app communicates only with logicalinvestor.net. No data is sent to any third party.

Your username and password are used once — to log in — and are never stored on the device. After a successful login, the app retrieves a personal access token that identifies your account to the site's content feeds. This token is stored in the device's encrypted keychain and is used for all subsequent content requests. You can view your personal access token at any time by visiting [logicalinvestor.net/my-feed-url](https://logicalinvestor.net/my-feed-url) while logged in.
