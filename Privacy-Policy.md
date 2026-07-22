# Privacy Policy

**Logical Investor** (the app) is a companion client for [logicalinvestor.net](https://logicalinvestor.net), a paid subscription service. This policy covers the app only.

## What the app collects

Nothing beyond what's required to show you your own subscription content:

- **Login credentials.** Your username and password are sent once, directly to logicalinvestor.net, to log you in. They are never stored on the device and never leave it except for that one login request.
- **Access token.** After login, the app stores a personal access token in your device's encrypted keychain (iOS Secure Store). This token authenticates requests to your logicalinvestor.net content and is not readable by other apps.
- **Read/unread state and preferences.** Which posts you've read, topic subscriptions, and app settings are stored locally, and on iOS synced across your own devices via your private iCloud account (Apple's iCloud Key-Value Store). This data is not accessible to us or anyone else.
- **Push notification token.** If you enable notifications, Apple issues a device push token, which is sent to our notification server (a Cloudflare Worker) solely to deliver your alerts. No other identifying information is attached to it beyond your access token, used to determine which content you have access to.

## What the app does not do

- No analytics, tracking, or advertising SDKs.
- No data is sold or shared with third parties.
- No data is collected for any purpose beyond operating the app's core features (displaying your subscription content and delivering alerts you opt into).

## Third parties

The app communicates only with **logicalinvestor.net** (your account content) and our own notification server used solely to relay Apple Push Notifications. No other third party receives any data from the app.

## Contact

Questions about this policy: [jwmelto@users.sourceforge.net](mailto:jwmelto@users.sourceforge.net)

*Last updated: July 2026*
