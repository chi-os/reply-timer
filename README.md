# reply-timer

A Reddit moderation app built on Devvit. It tracks whether new posts receive community engagement and whether post authors (OPs) join the discussion, using configurable timers and moderator controls.

## Source Code & Contributions

The source code for this project is fully open-source. You can view the code, report issues, or contribute directly on GitHub:
[chi-os/reply-timer](https://github.com/chi-os/reply-timer)

## How It Works

The app combines automated thread timers with an on-demand moderator watchdog. The automated timers can be configured independently, subject to their lifecycle:

- **Timer 1 — Initial community response:** Starts when an eligible post is submitted. If its wait time expires before a visible community member comments, the app applies the configured Scenario A action (do nothing, remove, or report the post to the modqueue).

- **Timers 2 and 3 — OP participation:** When the first visible community comment is created, Timer 1 is canceled. The warning and final-reply timers are then scheduled from that point, if enabled.

- **Optional warning (Timer 2):** Sends the configured warning after its own delay. `{{xy}}` is the time between the warning and final deadlines when the final timer is enabled and scheduled later; otherwise it is `0`.

- **Final reply timer (Timer 3):** If the OP has not made a qualifying reply by the deadline, the app applies the configured Scenario B action.

- **Manual comment watchdog:** Moderators can select **Enforce OP Reply to Comment** from a comment's context menu. The app posts a distinguished reply that pings the OP, starts a custom countdown, and applies the selected action if the OP does not reply to the watched comment or the bot's ping. This watchdog runs independently of the general post timers.

### Safety Valve & Ghost Protection

For the general post timers, an OP comment in the thread cancels all active timers if it meets the optional minimum character count. Shorter comments do not satisfy the requirement, so the timers continue. The minimum-length setting does not apply to the manual watchdog: a qualifying reply in that watched thread cancels its countdown.

Before a warning or final action, the app checks the 100 newest comments for a visible community comment. Removed, deleted, or filtered comments do not count. If none are visible, the app resets the general timer state instead of requiring a reply to an invisible comment. A `PostDelete` event also cancels the post's active general timers. Scheduled actions and notifications re-check that the post is accessible and live.

### Actions vs. Notifications

Moderation actions and notifications have separate settings for the automated scenarios. The manual watchdog has its own action choice and public ping. For automated timers, a notification is sent only if the post is still accessible and live when the app is about to send it. Consequently, removing the post suppresses a follow-up comment or Modmail notification.

#### Moderation Actions (What happens to the post/comment?)

- remove — Removes the post in an automated scenario or, for the manual watchdog, the selected post/comment. Automated post removals include a removal note.

- filter — Reports the post or comment directly into the modqueue for manual review.

- none / do nothing — Takes no moderation action; the item's existing moderation state is unchanged.

#### Notification Types (How is the user informed?)

- comment — Submits a distinguished comment under the thread. It is not stickied.

- modmail — Sends a private Modmail to the user on behalf of the subreddit.

- none — Sends no user notification. Any separately configured moderation action still runs.

## Key Features

- Cascading thread timers: A configurable empty-post timer, optional OP warning, and final OP-reply deadline.

- Manual Comment Watchdog: Pinpoint moderation tool directly in the comment menu to require OP answers on specific questions, complete with an automatic OP ping.

- Low-Effort OP Reply Filter: Set an optional minimum character count for OP responses to satisfy the general thread timers. Short phrases (e.g. "thanks", "ok") do not reset those timers.

- Deleted-post and ghost-comment protection: The app cancels general timers when a post is deleted and checks comment visibility before OP warning/final timers proceed. The visibility check covers the 100 newest comments.

- Native multilingual support (i18n): Out-of-the-box support for 7 languages (English, German, Spanish, French, Portuguese, Italian, Dutch). The bot translates its core notification templates and moderation notes.

- 3-Tier Smart Override Principle:

  - Leave text fields blank to use native, localized defaults.

  - Define global subreddit templates in App Settings.

  - Override individual texts on-the-fly when triggering the manual watchdog form.

- Custom Notification Engine: Configure distinguished comments or private Modmails for each automated scenario, with Markdown text and custom Modmail subjects. Notifications are skipped if the post has been removed or deleted.

- Dynamic Placeholders: Personalize automated notification text with:

  - `{{author}}` — The post author's username.

  - `{{action}}` — Renders as the localized equivalent of removed, filtered to the modqueue, or flagged.

  - `{{x}}` — The configured wait time in minutes for the empty-post or final-reply timer.

  - `{{xy}}` — The minutes between the warning and final deadlines, when applicable (warning text only).

  - `Modmail` — Automatically converts into a direct markdown link to compose a message to your subreddit's mod team.

- Manual watchdog text has its own placeholders: `{{op}}` / `{{target}}` (OP username), `{{minutes}}` (countdown), and `{{commenter}}` / `{{user}}` (author of the watched comment).

- Granular exceptions: Exclude moderators, approved users, users with verified email, users at or above configured total/community karma thresholds, or posts with specific flairs (e.g., Announcements, Megathreads).

## Localization & Internationalization

To make the app accessible for international communities, the bot features a central translation registry.

### Supported Languages

- `en` — English (Default)

- `de` — Deutsch (German)

- `es` — Español (Spanish)

- `fr` — Français (French)

- `pt` — Português (Portuguese)

- `it` — Italiano (Italian)

- `nl` — Nederlands (Dutch)

Missing your community's language? Feel free to request additional languages by opening an issue on our GitHub repository, or contact the developer (u/achchi) directly!

### How to use Localized Defaults

- In your Subreddit Mod Tools, navigate to the App Settings for reply-timer.

- Under 1. General Setup & Exceptions, locate the App Language dropdown and select your language (e.g., Deutsch).

- Scroll down to the notification and subject text fields. Clear all text and leave them completely BLANK.

- Save settings. Default notification text, subjects, and moderation notes will use the selected language.

## Configuration

Settings are fully integrated into Reddit's native Mod Tools (Mod Tools -> Apps -> reply-timer). The interface is grouped into clean, intuitive sections:

1. General Setup & Exceptions: App language, flair bypasses, karma rules, moderator/approved user exclusions.

2. Scenario A: Empty Post: Wait times, actions (remove/filter/none), and notification types (comment/modmail/none).

3. Scenario B: OP Does Not Reply: Minimum OP character threshold, final timer, warning timer, and associated actions/notifications.

4. Manual Comment Watchdog: Subreddit-wide default notification text for moderator-initiated comment watches.

## Changelog

### 3.2.1

- updated devvit 0.15.7

### 3.2.0

- updated devvit
- fixed messages when post is deleted

### 3.1.1

- updated devvit

### 3.1.0

- Added autoarchive for modmail

### 3.0.0

- Added Manual Comment Watchdog: Enforce OP replies to specific comments directly via the mod context menu (...).

- Added mandatory OP ping comment for manual watchdog actions.

- Added Low-Effort Reply Filter: Optional minimum character length requirement for OP comments.

- Added Ghost Comment & AutoMod Filter Protection: Automatically verifies comment visibility before executing timers.

- Added full i18n localization support for Manual Watchdog notices and mod log reasons.

- 3-tier text resolution: Form prompt override > Subreddit settings default > Native i18n fallback.

### 2.1.1

- Listing in app directory

### 2.1.0

- Reddit API Migration 0.13.4 -> 0.14.1

- Autoarchive for Modmail

### 2.0.0

- Implemented 3-Stage Cascading Timer System.

- Added optional Warning Timer to notify users before their post is actioned.

- Added {{xy}} placeholder for remaining time calculations.

- Added support for customizable Modmail subjects for all scenarios.

- Major architectural overhaul for robust state tracking and timer independence.

### 1.0.0

- Added Language support de, es, fr, pt, it, nl

- Interface updates for Language support

### 0.0.6

- Reddit API Migration 0.13.3 -> 0.13.4

### 0.0.4

- Initial MVP
