# Focus Tab

A Momentum-style Chrome extension that turns every new tab into a calm focus
dashboard: a clock with a greeting, a to-do list, today's Google Calendar
events and a Pomodoro focus timer.

![Focus Tab on a new tab: today's calendar on the left, a running 17:42 focus timer in the middle, tasks on the right](docs/screenshot.png)

*Screenshot of the unpacked extension in Chromium, with sample tasks and
sample calendar events.*

## Purpose

I wanted the new tab page to help me focus instead of pulling me towards
other sites. Focus Tab replaces Chrome's new tab page with one screen that
answers three questions: what is on my calendar today, what do I still have to
do, and how long is left in this focus session.

What it does:

- **Clock and greeting** that follow the time of day. The background colour
  changes from dawn to day, dusk and night.
- **To-do list with ticks.** Ticked tasks stay visible but are struck through.
- **Today's Google Calendar events**, sorted by time. The current event is
  highlighted and past events fade.
- **Focus timer**: 25 minutes of focus, then a 5-minute break (both
  adjustable). It keeps running across tabs and sends a notification when a
  phase ends.
- **Opens every time Chrome starts**, even if Chrome's "On startup" setting
  would skip the new tab page.

The requirements and acceptance criteria were written first, in the
[PM document](docs/pm-document.md).

## Data collection

| Source | What | How |
| --- | --- | --- |
| Google Calendar API v3 | Today's events from the user's primary calendar: title, start and end time | `events.list` with `timeMin`/`timeMax` set to today, read-only scope `calendar.readonly`, OAuth token from `chrome.identity.getAuthToken`. Fetched when a tab opens and every 15 minutes. |
| The user | Tasks, name for the greeting, timer lengths, 12/24-hour clock | Typed into the dashboard and the Settings dialog |
| The device clock | Time, date, part of the day | JavaScript `Date` |

Nothing is scraped and there are no other APIs, analytics or tracking. The
calendar is optional: everything else works without it.

## Data persistence

Everything is stored on the user's own device in `chrome.storage.local`.
There is no server and no account.

| Key | Stored | Why |
| --- | --- | --- |
| `tasks` | Each task's text and whether it is ticked | Tasks survive closing Chrome |
| `settings` | Name, focus and break minutes, clock format | Preferences survive restarts |
| `timer` | Phase (focus/break), running or paused, end time | Every open tab and the background script show the same time |
| `calConnected`, `calCache` | Whether the calendar is connected; today's events (title and times only) | Events appear instantly and stay visible offline; the cache is only used on the day it was fetched |

Why `chrome.storage` and not `localStorage`: the background service worker
(which fires the timer and notifications) cannot read `localStorage`, and
`chrome.storage.onChanged` keeps all open tabs in sync. The Google sign-in
token is kept by Chrome itself, not by the extension. Settings > **Delete all
data** clears all of the above and revokes calendar access. The timer is
reset whenever Chrome starts, as the PM document requires.

## User interaction

1. Open a new tab. The dashboard appears; it also opens by itself when Chrome
   starts.
2. **Tasks:** type in "Add a task" and press Enter. Click the circle to tick
   or untick a task, and × to delete it.
3. **Timer:** click **Start**, then **Pause/Resume** or **Reset**. When time
   is up you get a notification and the break starts automatically.
4. **Calendar:** click **Connect Google Calendar** and allow read-only
   access (needs the one-time setup below).
5. **Settings** (bottom right): your name for the greeting, focus and break
   length, 12-hour clock, disconnect the calendar, delete all data.

## Setup

**Requirements:** Google Chrome (desktop, Manifest V3). No dependencies,
no build step and no packages to install.

### 1. Load the extension

1. Download this repository (**Code > Download ZIP**, then unzip, or
   `git clone`).
2. Open `chrome://extensions` and switch on **Developer mode** (top right).
3. Click **Load unpacked** and select the `focus-tab` folder (the one that
   contains `manifest.json`).
4. Open a new tab. Tasks, timer and settings work right away.

### 2. Connect Google Calendar (optional, one-time)

Google requires every app that reads calendars to have its own OAuth client.
It is free. `manifest.json` ships with a placeholder client ID, so until you
do this the calendar panel says that sign-in is not set up.

1. Go to <https://console.cloud.google.com> and create a project.
2. **APIs & Services > Library:** enable **Google Calendar API**.
3. **APIs & Services > OAuth consent screen:** choose **External**, enter an
   app name and your support email, and add the scope
   `.../auth/calendar.readonly`. While the app is in *Testing*, add your
   Google account under **Test users**.
4. **APIs & Services > Credentials > Create credentials > OAuth client ID:**
   - Application type: **Chrome extension**
   - Item ID: `pidilcikkefggphgibdddgjbhdcckpdo`
5. In `focus-tab/manifest.json`, replace
   `YOUR_CLIENT_ID.apps.googleusercontent.com` with your client ID.
   Do not commit your own client ID back to a public repository.
6. On `chrome://extensions`, click the reload icon on Focus Tab, open a new
   tab and click **Connect Google Calendar**.

The extension ID above stays the same on every computer because
`manifest.json` contains a `key` field. That is a **public** key, not a
secret; the matching private key is not part of this repository. To publish
on the Chrome Web Store, remove the `key` field first: the store assigns its
own ID, which then needs its own OAuth client.

### Permissions

| Permission | Why |
| --- | --- |
| `storage` | Save tasks, settings and timer state |
| `alarms` | Fire the timer when time is up, even with no tab open |
| `notifications` | Say when a focus session or break ends |
| `identity` | Google sign-in for the calendar |
| `tabs` | At startup, check whether a dashboard tab is already open |
| `googleapis.com` hosts | Read today's events and revoke access on disconnect |

### Files

```
focus-tab/
  manifest.json   extension config, permissions, OAuth client ID placeholder
  background.js   service worker: timer alarms, notifications, startup tab
  newtab.html     the dashboard markup
  styles.css      layout and the time-of-day sky
  newtab.js       tasks, timer, calendar, settings
  icons/          extension icons
docs/
  pm-document.md  requirements and acceptance criteria
  screenshot.png
AUDIT.md          publication audit
```

## Learning

> **To do before submitting:** write this section yourself, in your own words.
> It is graded on what *you* learned and can explain. Some points you could
> cover:
>
> - Why the timer lives in `chrome.alarms` and the background service worker
>   instead of a `setInterval` in the page (Manifest V3 service workers sleep).
> - The difference between `chrome.storage` and `localStorage`.
> - How OAuth works here, and why every app needs its own client ID.
> - Chrome's "On startup" setting overriding the new tab page, and how the
>   extension works around it.
> - How writing the PM document and acceptance criteria first shaped the
>   build, and a challenge you hit and how you approached it.

## Limitations and assistance

**Limitations**

- Google Calendar needs your own Google Cloud OAuth client (setup step 2).
  While the consent screen is in *Testing*, only the listed test users can
  connect.
- Only the primary calendar and only today's events are shown.
- Google sign-in uses `chrome.identity.getAuthToken`, which works in Google
  Chrome; other Chromium browsers may not support it.
- The timer stops when Chrome closes and does not resume (a deliberate rule
  in the PM document).
- Unlike Momentum, there are no background photos: the background is a
  colour gradient that follows the time of day, so the extension makes no
  requests other than the calendar.
- Not published on the Chrome Web Store; it is loaded unpacked.
- The automated check in [AUDIT.md](AUDIT.md) covers tasks, timer, settings
  and data deletion in Chromium. The Google sign-in needs a real OAuth client
  and was not part of it, nor were the "10 restarts" and "after a Chrome
  update" criteria of the PM document.

**Assistance**

- Built with help from Claude (Anthropic), an AI assistant, which wrote most
  of the HTML, CSS and JavaScript from my PM document and tested the
  unpacked extension in a headless Chromium.
- Idea and layout inspired by [Momentum](https://momentumdash.com); no
  Momentum code or assets are used.
- APIs: [Chrome extension APIs](https://developer.chrome.com/docs/extensions/reference/api)
  and the [Google Calendar API](https://developers.google.com/calendar/api).
- No external libraries, frameworks, fonts or images: system fonts only.
