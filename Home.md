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
| **Members Forum** | General member discussion |
| **Stock Insights** | Stock-specific discussion (paid add-on) |
| **Options Insights** | Options-specific discussion (paid add-on) |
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

> **Screenshot: Expanded topic with posts**

---

## Staying Current

### Automatic Refresh

The app refreshes feeds automatically in the background — both while you're using it and while it's closed. When you return to the app, badge counts are already up to date.

You can control how often the foreground refresh fires in **Settings → Refresh Interval**.

### Pull to Refresh

Swipe down on any feed to force an immediate refresh.

---

## Notifications

The app can notify you when new posts appear, even when the app is closed.

### Enabling Notifications

Go to **Settings → Notifications** and turn on **Enable Notifications**. The app will ask for permission the first time.

### Filtering Notifications

By default, no notifications are sent. You can configure two filters:

**Author filter** — notify only when specific authors post. Add an author name to the list; the app matches by partial name (e.g., "Sean" matches "Sean Hyman").

**Minimum content length** — skip very short posts (replies, acknowledgments). The slider sets the minimum number of characters a post must contain to trigger a notification.

Both filters must pass for a notification to fire.

### Adding Authors Quickly

Long-press any post or topic preview to add that post's author directly to your notification whitelist. You don't need to type the name manually.

> **Screenshot: Long-press menu**

---

## Settings

| Setting | What it does |
|---------|-------------|
| **Refresh Interval** | How often the app checks for new content while you're using it (default: 30 minutes) |
| **Stock Insights / Options Insights** | Show or hide these tabs if you have access but don't want them cluttering the tab bar |
| **Notifications** | Enable/disable, author whitelist, minimum content length |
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
Check that notifications are enabled both in **Settings → Notifications** and in the iOS/Android system Settings for the app. Also confirm you have at least one author in the whitelist — without a filter, no notifications fire.

**I want to log in with a different account.**  
Go to **Settings → Log Out**, then log in with the new credentials.

---

## Privacy

The app communicates only with logicalinvestor.net. No data is sent to any third party. Your credentials are stored in the device's encrypted keychain and are never transmitted except to the logicalinvestor.net login endpoint.