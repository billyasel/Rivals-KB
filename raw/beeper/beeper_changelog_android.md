---
site: beeper
source_url: https://www.beeper.com/changelog/android
crawled_at: 2026-07-06T23:16:24Z
---

[Skip to content](https://www.beeper.com/changelog/android#wp--skip-link--target)

[Download for free](https://www.beeper.com/download/now?ref=landing) [Account](https://www.beeper.com/account)

v4.48.1 [1 week ago](https://www.beeper.com/changelog/android/4.48.1/)

### New Features ✨

- LINE Support
  - One of the most popular networks in Asia comes to Beeper!
  - ⚙️ → Chat Accounts → Add Account → LINE
- Raise-to-listen support 👂🏻
  - Unheard on-screen voice notes can now be played automatically when raising your device to your ear

### Bug Fixes & Optimizations 🛠️

- Fixed an issue where…
  - generated video thumbnails wouldn't render in the inbox
  - the app would unnecessarily restart when connecting or disconnecting a hardware keyboard
  - the app could crash during the reconnection process
  - some messages' disappearing-message expiry state was missed until you reopened the chat
  - Telegram and WhatsApp contact lists could fail to parse correctly
  - nonstandard characters in filenames could cause attachment sends to fail
  - auto-archived chats didn't refresh correctly after a reaction
  - GIF-to-video conversions could show a green edge, and inline animations rendered less smoothly
  - verification emojis could be invisible on certain older android versions
  - connecting LinkedIn might just show you a white screen and nothing else
  - your own messages could incorrectly show as matches in message search
  - single-person chats were unintentionally using display rules for group chats
  - rare crashes from a variety of edge cases
  - improved memory usage and overall stability

v4.47.2 [3 weeks ago](https://www.beeper.com/changelog/android/4.47.2/)

### Bug Fixes & Optimizations 🛠️

- Fixed various stability issues related to Instagram

v4.47.1 [4 weeks ago](https://www.beeper.com/changelog/android/4.47.1/)

### New Features ✨

- Sticker Packs 🍒
  - Beeper Android now supports importing sticker packs from remote networks
  - Settings -> Chat Accounts -> <Account> -> Manage image packs
  - Import packs already associated with the account, or via URL, e.g.
    - WhatsApp: [https://wa.me/stickerpack/IntrovertLife](https://wa.me/stickerpack/IntrovertLife)
    - Telegram: [https://t.me/addstickers/LovelyPeachy](https://t.me/addstickers/LovelyPeachy)
- You can now mark individual messages as unread to better manage your conversations
- Email addresses in messages are now automatically tappable to start an email

### Labs 👩‍🔬

- Jump to Date 📆
  - When scrolling in a chat, tap the floating date header to easily navigate to any date's chats
  - Settings -> Labs -> Jump to Date

### Bug Fixes & Optimizations 🛠️

- Improved the "Frequently Contacted" calculation for better relevancy
  - Previously: `rank = sent_count`
  - Now: `rank = sent_count * 30d / (30d + time_since_last_sent)`
  - Additionally, anyone not messaged in 6 months cannot be considered as "Frequently Contacted" at all
- Fixed an issue where…
  - Slack login and Discord two-factor login could fail in the in-app browser
  - the Twitter login web view would appear squished
  - a noisy "unread messages since your last sync" notification would appear unnecessarily
  - copying a voice note transcription could fail
  - photos from the camera could appear with the wrong orientation
  - GIFs didn't always render correctly
  - playlist files (.m3u, etc) were mistakenly treated as audio
  - drafts could be lost due to a race condition
  - a "+" at the start of a line was incorrectly styled as a list marker in the composer
  - reactions weren't always de-duplicated correctly
  - one-minute reminders fired at the wrong time.
  - logins could fail due to races, premature re-login attempts, or expired recovery tokens
  - muted accounts would still surface room invites — account mute settings are now respected
  - cancelled and declined invites didn't render correctly
  - removal messages weren't shown when a group admin removed someone
  - conversations could occasionally display stale media previews
  - the composer could slip behind the status bar when enlarging the attachment picker
  - the chat options sheet could wobble between states if it got too tall

v4.46.3 [2 months ago](https://www.beeper.com/changelog/android/4.46.3/)

### Bug Fixes & Optimizations 🛠️

- Fixed some issues with the bridge connection process

v4.46.0 [3 months ago](https://www.beeper.com/changelog/android/4.46.0/)

### Bug Fixes & Optimizations 🛠️

- Notifications now fire in every case when you receive a new chat invite
- Fixed an issue where…
  - custom emojis could render incorrectly
  - sharing some content into Beeper through the system share sheet would fail
  - outgoing media couldn't be forwarded or downloaded
  - the app could crash when a network name was missing
  - links with mixed casing (like `HtTPs`) couldn't be opened
  - rapid double-taps on important buttons could trigger the action twice

v4.45.2 [3 months ago](https://www.beeper.com/changelog/android/4.45.2/)

### New Features ✨

![v4.45.2](https://www.beeper.com/wp-content/uploads/2026/04/changelog-image-33ea168a-a370-8057-9a36-d02dbe321b8b-2.gif)

- The Quick Switcher graduates from Labs 🧑🏻‍🔬 – thanks to everyone who provided feedback!
  - Quickly jump from chat-to-chat without ever navigating back to your inbox
  - ⚙️ → Preferences → Quick Conversation Switcher

### Bug Fixes & Optimizations 🛠️

- Fixed an issue where…
  - Chats could get in a weird state causing them to appear unread
  - the app could crash when responding to a message request
  - reactions sent from other clients couldn't be deleted
  - changing the playback speed of voice notes could cause them to not play at all
  - device verification could get stuck in some cases

v4.44.1 [3 months ago](https://www.beeper.com/changelog/android/4.44.1/)

### Bug Fixes & Optimizations 🛠️

- Fixed an issue where…
  - Messages sent via share to multiple chats only being delivered to one
  - Fixed a problem during login & device verification when we would present "Last seen: January 1, 1970" when no information was available
  - The CAPTCHA prompt could be too small to interact with on some devices for Facebook
  - Chat network connectivity status could appear stale or out of sync in the UI
  - The inbox content could get clipped behind the toolbar
- Improved On-Device Telegram connection reliability after app restarts
- Improved Facebook & Instagram on-device connection to fix connectivity issues

v4.43.1 [4 months ago](https://www.beeper.com/changelog/android/4.43.1/)

### Bug Fixes & Optimizations 🛠️

- Fixed an issue where…
  - Navigation could be generally weird with bubbles open
  - The app could get stuck on the splash screen after certain navigation actions
  - The back button was missing in certain cases
  - Forwarding a message to multiple chats could skip some of the selected chats
  - Searching for rooms on tablet layout could fail to navigate correctly
  - Sending media could occasionally be corrupted due to a transcoding race condition
  - Attachments could become stale if the sending flow was interrupted and retried

v4.42.6 [4 months ago](https://www.beeper.com/changelog/android/4.42.6/)

### Bug Fixes & Optimizations 🛠️

- Fixed an issue where…
  - the app would crash when launching on Android 8, 9, & 10
  - the app could crash when opening a link with no browser installed
  - the app could crash when logging out before verification was complete
  - the app could crash when navigating to the sticker maker
  - reaction sync could get stuck in an endless loop
  - the scheduled send icon didn't clear from the inbox after deleting a scheduled message
  - refreshing device media repeatedly could cause performance issues

v4.40.0 [4 months ago](https://www.beeper.com/changelog/android/4.40.0/)

### Bug Fixes & Optimizations 🛠️

- Fixed an issue where…
  - Messages weren’t following LTR rules correctly (e.g. Arabic, Hebrew)
  - Tab characters could be dropped or rendered incorrectly in messages
  - The app could freeze (ANR) when scrolling through long message lists
  - Text messages were cut off when opening the context menu
  - Long-pressing a link would accidentally trigger while scrolling
  - Long-pressing a message on a link didn't work correctly
  - Navigating to older messages via search didn't work properly
  - The message composer could be in a weird state with overlapping or missing text
  - The Signal QR code sharing link could get pushed off-screen
  - Media that hadn't finished sending could be lost from cache (and fail to send)
  - Reply thread counts didn't display correctly on older Android devices
  - The app could rarely get stuck during startup due to a sync issue

View specific version: Select a version
v4.48.1 - 06/25/2026
v4.47.2 - 06/12/2026
v4.47.1 - 06/05/2026
v4.46.3 - 05/14/2026
v4.46.0 - 04/20/2026
v4.45.2 - 04/10/2026
v4.44.1 - 03/27/2026
v4.43.1 - 03/18/2026
v4.42.6 - 03/09/2026
v4.40.0 - 02/24/2026
v4.39.0 - 02/11/2026
v4.38.3 - 02/02/2026
v4.38.1 - 01/20/2026
v4.36.4 - 12/08/2025
v4.35.0 - 11/04/2025
v4.33.1 - 10/06/2025
v4.32.1 - 09/16/2025
v4.31.1 - 09/03/2025
v4.29.0 - 07/30/2025
v4.28.2 - 07/22/2025
v4.28.1 - 07/18/2025
v4.27.1 - 06/26/2025
v4.26.0 - 05/28/2025
v4.25.0 - 05/08/2025
v4.24.2 - 04/03/2025
v4.23.0 - 03/26/2025
v4.22.3 - 03/10/2025
v4.21.0 - 02/24/2025
v4.20.0 - 02/10/2025
v4.19.0 - 12/20/2024
v4.17.78 - 11/04/2024
v4.18.0 - 11/04/2024
v4.17.64 - 10/28/2024
v4.17.37 - 10/10/2024
v4.17.4 - 10/02/2024
v4.14.122 - 09/23/2024
v4.14.68 - 09/05/2024
v4.13.74 - 08/07/2024
v4.13.46 - 07/30/2024
v4.12.28 - 07/11/2024
v4.13.41 - 07/11/2024
v4.10.68 - 06/19/2024
v4.10.33 - 06/04/2024
v4.10.25 - 05/30/2024
v4.10.21 - 05/29/2024
v4.12.7 - 05/29/2024
v4.10.8 - 05/17/2024
v4.8.44 - 04/09/2024
v4.6.1 - 04/08/2024
v4.3.10 - 04/02/2024
v4.1.48 - 03/22/2024
v4.2.16 - 03/21/2024
v2.22.25 - 10/13/2023
v2.22.19 - 10/10/2023
v2.22.10 - 09/14/2023
v2.21.1 - 08/30/2023
v2.20.69 - 08/18/2023
v2.20.55 - 08/15/2023
v2.20.66 - 08/11/2023
v2.20.20 - 07/28/2023
v2.19.90 - 07/20/2023
v2.19.89 - 07/13/2023
v2.19.87 - 07/12/2023
v2.19.78 - 07/06/2023
v2.19.66 - 06/29/2023
v2.19.57 - 06/21/2023
v2.19.36 - 06/13/2023
v2.19.30 - 06/07/2023
v2.19.20 - 06/02/2023
v2.19.5 - 05/28/2023
v2.18.71 - 05/24/2023
v2.18.55 - 05/18/2023
v2.18.51 - 05/15/2023
v2.18.45 - 05/12/2023
v2.17.13 - 04/20/2023
v2.17.11 - 04/18/2023
v2.17.5 - 04/12/2023
v2.16.34 - 04/07/2023
v2.16.14 - 03/24/2023
v2.15.24 - 03/14/2023
v2.14.9 - 02/21/2023
v2.13.11 - 02/15/2023
v2.12.22 - 02/08/2023
v2.11.5 - 01/30/2023
v2.10.18 - 01/19/2023
v2.10.3 - 01/06/2023
v2.8.12 - 12/20/2022
v2.9.25 - 12/20/2022
v2.8.5 - 12/13/2022
v2.6.13 - 11/30/2022
v2.5.8 - 11/23/2022
v2.4.12 - 11/16/2022
v2.4.2 - 11/08/2022
v2.2.25 - 11/01/2022
v2.2.6 - 10/31/2022
v2.2.4 - 10/10/2022
v1.15.19 - 07/08/2022
v2.0.157 - 07/08/2022
v1.15.17 - 06/30/2022
v1.14.28 - 06/19/2022
v1.13.15 - 05/23/2022
v1.12.7 - 05/04/2022
v1.10.8 - 04/25/2022
v1.9.6 - 04/13/2022
v1.7.6 - 04/07/2022
v1.6.10 - 04/04/2022
v1.5.10 - 03/23/2022
v1.3.8 - 03/14/2022
v1.2.11 - 02/24/2022
v1.1.1 - 02/11/2022
v1.0.22 - 02/10/2022
v0.15.9 - 02/02/2022
v0.14.13 - 01/27/2022
v0.11.18 - 01/20/2022
v0.13.5 - 01/20/2022
v0.10.9 - 12/19/2021
v0.9.9 - 12/09/2021
v0.8 - 11/24/2021
v0.7.7 - 11/12/2021
v0.4.16 - 10/28/2021
v0.5.5 - 10/28/2021
v0.4.10 - 10/15/2021
v0.2.8 - 09/16/2021
v0.0.44 - 09/09/2021
v0.1.0 - 09/02/2021
v0.0.38 - 08/21/2021
v0.0.29 - 08/05/2021
v0.0.19 - 06/16/2021
v0.0.17 - 06/08/2021
v0.0.16 - 06/08/2021
v0.0.15 - 06/03/2021
v0.0.10 - 05/13/2021

## Search results

Magnifying Glass
Search

Close search results

## No results found

FiltersShow filters

Sort by:

Relevance•Newest•Oldest

## Filter options

Close Search

[Search powered by Jetpack](https://jetpack.com/upgrade/search/?utm_source=poweredby)
