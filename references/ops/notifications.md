# Notifications: push, email and chat bots

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*How do apps reach people outside the app (phone push, web push, email, chat) while avoiding cloud push services where possible?*

There is no fully cloud-free push to phones: iOS background delivery always goes through Apple (APNs), and Web Push in Chrome travels over Google's FCM endpoint, though the payload is end-to-end encrypted. The honest owner-friendly setup is: local notifications for anything schedulable, standard Web Push (VAPID, encrypted payloads) for web and iOS home-screen apps, self-hosted ntfy/UnifiedPush for your own Android apps, a transactional email API with an EU region for email, and Telegram (or Matrix) bots for operator alerts.

## Recommendation

- **Default:** Native apps: APNs/FCM directly; web apps: Web Push with VAPID; email: a transactional API with SPF/DKIM/DMARC; alerts: a chat bot or ntfy
- **Runner-up:** Gotify for Android push if you only need a single app with its own socket; Matrix instead of Telegram where messages carry other people's personal data
- **Switch when (most common):** Best deliverability → Postmark (US-based); EU-owned email → Brevo/Mailjet; mass-market Android → FCM
- **Why:**
  - It minimises cloud push as far as physics allows: only Apple's leg (iOS) and the browser vendor's encrypted relay remain, and both are unavoidable
  - ntfy doubles as the alert channel for Uptime Kuma and backups, so one server covers apps and ops.
  - Deliverability is the hard part of email; an EU or EU-region API avoids residential-IP blocklists.
- **Choose otherwise when:**
  - Native iOS app with server-triggered alerts → APNs is the only option; send it directly from your server, not via Firebase or Expo
  - Mass-market Android app → FCM direct (UnifiedPush adoption is too low for strangers)
  - Highest deliverability for receipts/password resets → Postmark (a US company: not an EU processor)
  - Fully EU-owned email processor required → Brevo, Mailjet or Scaleway TEM

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Local notifications (on-device scheduling)** | The app schedules its own notifications (expo-notifications, Android AlarmManager/WorkManager) without any server push. | n/a (OS APIs; expo-notifications MIT) | library | Reminders, daily briefings, offline-first apps | the trigger happens on the server (a new message, a finished job) |
| **Web Push (VAPID, RFC 8030/8291/8292)** | Standard browser push via the Push API; iOS/iPadOS home-screen web apps since 16.4, Declarative Web Push since 18.4. | open standards; pywebpush MPL-2.0, web-push (npm) MIT | both | Web apps and iOS users of your web apps | your users are on native Android apps without a browser context |
| **ntfy / UnifiedPush / Gotify (self-hosted push to Android)** | Self-hosted pub-sub push servers; UnifiedPush is an open protocol where a distributor app (ntfy) delivers pushes to any supporting app. | ntfy Apache-2.0/GPL-2.0 dual; UnifiedPush libraries Apache-2.0; Gotify MIT | self-hosted | Your sideloaded Android apps and operator alerts | mass-market consumer apps where users won't install a second app |
| **APNs / FCM direct, Expo push, OneSignal** | The platform push services, directly or through an aggregator. | proprietary services | hosted | Native iOS apps; mass-market Android apps from Google Play | you distribute APKs directly and avoid cloud push (your rule) |
| **Transactional email APIs: Amazon SES, Postmark, Resend, Brevo/Mailjet** | Hosted sending with DKIM/SPF setup, bounce handling and webhooks. | proprietary services | hosted | Sign-up, password reset, receipts, waitlist confirmations | n/a: almost every app with accounts needs one |
| **Self-hosted mail (Stalwart, Postfix)** | Run your own SMTP/IMAP/JMAP server. | Stalwart AGPL-3.0 + Enterprise License; Postfix IPL/EPL | self-hosted | Receiving mail or internal mail; sending only via a relay | transactional email is critical; deliverability is the whole game |
| **Chat bots: Telegram Bot API, Matrix** | Send alerts, approvals and content to chats; Matrix is a federated, self-hostable protocol. | Telegram API free (proprietary service); Matrix spec open, Synapse AGPL-3.0, Element AGPL-3.0 | both | Operator alerts and personal bots (Telegram); team/privacy-sensitive channels (Matrix) | customer-facing messages that contain personal data (Telegram) |

## Pros and cons

- **Local notifications (on-device scheduling)** (very mature)
  - Pros: No third party, works offline, zero cost · Perfect for reminders, briefings and anything with a known time
  - Cons: Can't react to server events in real time · Android 12+ exact-alarm permissions and OEM battery killers delay alarms
- **Web Push (VAPID, RFC 8030/8291/8292)** (mature; Declarative Web Push shipped in iOS 18.4 (2025-03) and Safari 18.5 on macOS)
  - Pros: No vendor account or SDK: your server signs with VAPID keys · Payload encrypted end-to-end; the push service sees only metadata · Works for PWAs on iOS without App Store
  - Cons: Messages still transit the browser vendor's push service (Chrome → FCM, Safari → Apple, Firefox → Mozilla) · iOS requires the user to add the app to the home screen first · Subscriptions expire silently; prune 404/410 endpoints
- **ntfy / UnifiedPush / Gotify (self-hosted push to Android)** (ntfy mature (2.2x, Postgres backend option); UnifiedPush 5 years old in 2026; Gotify mature but WebSocket-only)
  - Pros: No Google or Firebase for Android · ntfy is also a trivial alert channel: `curl -d msg ntfy.example/topic` · UnifiedPush lets one persistent connection serve all your apps
  - Cons: Users must install the ntfy app as distributor (or your app keeps its own socket) · iOS: self-hosted ntfy still relays a content-free wake-up through ntfy.sh/APNs · Doze and OEM battery savers can delay delivery
- **APNs / FCM direct, Expo push, OneSignal** (very mature)
  - Pros: Most reliable background delivery, battery-efficient · Required for native iOS apps
  - Cons: Google/Apple accounts, SDKs and (for FCM) Google Play Services on device · Expo/OneSignal add another US processor in between
- **Transactional email APIs: Amazon SES, Postmark, Resend, Brevo/Mailjet** (all mature; SES ~$0.10/1,000 mails with EU regions (Frankfurt, Ireland); Postmark ~$15/10k with top deliverability; Resend ~$20/50k, developer-friendly; Brevo and Mailjet are French (EU) companies)
  - Pros: Good IP reputation and deliverability out of the box · Webhooks for bounces and complaints
  - Cons: US providers process recipient addresses: DPA needed · SES needs sandbox exit and more DIY
- **Self-hosted mail (Stalwart, Postfix)** (Stalwart 1.0 first stable 2026-10-26 (no in-place upgrade from 0.16); Postfix decades old)
  - Pros: Full control, no processor · Stalwart: one Rust binary with SPF/DKIM/DMARC, spam filter, JMAP
  - Cons: Residential IPs are blocklisted (Spamhaus PBL); needs a VPS with clean IP and rDNS · Warming reputation and handling abuse is ongoing work
- **Chat bots: Telegram Bot API, Matrix** (both mature)
  - Pros: Telegram: free, instant, inline buttons for approvals, works everywhere · Matrix: self-hosted in the EU, E2E encryption, bridges
  - Cons: Telegram stores bot chats unencrypted on its servers; unsuited for customers' personal data · Matrix servers (Synapse) are heavy to run

## Traps

- Believing Web Push avoids Google: Chrome subscriptions are FCM endpoints. The payload is encrypted, the metadata isn't.
- Holding a WebSocket open in an Android foreground service for push: battery drain, Android 14 foreground-service type rules, and OEM killers.
- Sending mail from a home IP or shared-hosting PHP mail(): blocklisted or spam-foldered.
- Missing DMARC and one-click unsubscribe: Gmail, Yahoo (2024) and Microsoft (2025) reject or junk bulk mail without them.
- Putting personal data in push payloads that show on lock screens; send a 'you have a message' and fetch details in-app.
- Never pruning dead Web Push subscriptions (410 Gone), which slows sends and fills logs.
- Using public ntfy.sh topics for anything sensitive; topics are guessable unless you self-host with auth.

## Sources

- [Android: schedule exact alarms](https://developer.android.com/develop/background-work/services/alarms/schedule), 2026
- [Meet Declarative Web Push (WebKit)](https://webkit.org/blog/16535/meet-declarative-web-push/), 2025-03
- [RFC 8291: Message Encryption for Web Push](https://www.rfc-editor.org/rfc/rfc8291), 2017
- [5 years of UnifiedPush (F-Droid)](https://f-droid.org/2026/01/08/unifiedpush-5-years.html), 2026-01
- [ntfy docs: iOS instant notifications (upstream-base-url)](https://docs.ntfy.sh/config/#ios-instant-notifications), 2026
- [Apple Push Notification service](https://developer.apple.com/documentation/usernotifications), 2026
- [Resend vs Postmark vs Mailgun for solo developers 2026](https://dev.to/devtoolpicks/resend-vs-postmark-vs-mailgun-for-solo-developers-in-2026-5gfl), 2026
- [Gmail email sender guidelines](https://support.google.com/a/answer/81126), 2026
- [Stalwart 1.0 reaches first stable release (Linuxiac)](https://linuxiac.com/?p=221776), 2026-10
- [Telegram Bot API](https://core.telegram.org/bots/api), 2026
