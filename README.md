# Echo

> An Android alarm for people who sleep through regular alarms: it keeps coming back until you unlock your phone, open the app and press the "Turn off upcoming alarm instance" button manually.

[![Licence: MIT](https://img.shields.io/github/license/dvynsh3/Echo-Alarm)](LICENSE) [![Latest release](https://img.shields.io/github/v/release/dvynsh3/Echo-Alarm)](../../releases)

**Try it:** [Releases](../../releases) (download the APK)  ·  **Status:** active  ·  **Platform:** Android 8.0 and later

![Three phone screens: the alarm ringing with a circle being swiped to turn it off, the home screen reading "Alarm in 16 hours 17 minutes" with a Turn off upcoming alarm instance button above two alarm cards, and the alarm editor with sound, volume, snooze and auto-repeat settings.](docs/screenshots/echo-alarm-hero.png)

## Why this exists
- **Who:** people who instead of snoozing just turn off a regular alarm half-asleep and oversleep.
- **Before:** a regular alarm is easy to dismiss without waking up. Puzzle-style alarm apps are always too over-the-top and a hassle.
- **Now:** the alarm repeats every few minutes (you choose how often) until you unlock your phone, open Echo and tap the "Turn off upcoming alarm instance" button. In my own use that effort alone was enough to wake me fully, however sleepy I was.

## What it does
- **Wakes you properly.** Set alarms with repeat days, a label, sound, volume, gradual volume and vibration. Turn on auto-repeat and swiping the ring screen only silences it until the next ring.
- **Ends one ring, not the whole alarm.** The banner at the top of the app names the next ring and has a **Turn off upcoming alarm instance** button, with Undo. A weekday alarm skips to its next day and keeps its time, days and settings. While one is ringing, the banner offers **Turn off ringing alarm** instead.
- **Dismisses with a swipe.** Swipe the ring screen to turn off or silence. **Delay 5 mins** (or the alarm's own snooze) delays only that ring and never changes the schedule.
- **Stays out of the way when you are busy.** In normal use the alarm opens as a full-screen ring screen. During calls, meetings and full-screen apps it shows a compact notification instead. Home and Back leave the ring screen and the alarm keeps ringing.
- **Plan your morning.** A notification with a live countdown appears 15 minutes before each alarm, with Turn off and Snooze 5 mins options. A daily 10:30 pm reminder says what rings tomorrow morning, or that nothing does.
- **Manage your list.** Pin, duplicate, reorder by pressing and holding, and delete, with an optional warning before deleting.
- **Time things.** Timer with editable presets, stopwatch with laps, a live status-bar pill and picture-in-picture, and home-screen widgets.
- **Keep your setup.** JSON backup and restore, light, dark or system theme, accent colour, and defaults for new alarms.

![The ring screen of an auto-repeat alarm reading "Swipe to silence", "Rings again in 5 mins" and a Delay 5 mins button, then the same screen mid-swipe with a translucent circle growing around the silence button.](docs/screenshots/echo-alarm-flow-1.png)
![The banner reading "Alarm in 16 hours 17 minutes", "Morning, Tomorrow 8:00 am" and an outlined button "Turn off upcoming alarm instance".](docs/screenshots/echo-alarm-flow-2.png)
![The Echo upcoming-alarm notification for an alarm at 3:46 pm, ringing in 1 minute with a live countdown, and two buttons: Turn off and Snooze 5 mins.](docs/screenshots/echo-alarm-flow-3.png)

<details><summary>More screens</summary>

![The alarm editor: repeat-day chips, label, sound, volume, vibration, gradual volume, snooze, auto repeat every 2 minutes, and a delete, save and close row.](docs/screenshots/echo-alarm-editor.png)
![The timer with hours, minutes and seconds wheels and three presets, and the stopwatch with a dial, Lap and Start buttons.](docs/screenshots/echo-alarm-timer-stopwatch.png)

</details>

## Quick start
1. Download the APK from the latest [release](../../releases) and open it on your Android phone. Allow installing from that source if Android asks.
2. Open Echo. Allow notifications, and "Display over other apps" when asked.
3. Tap **+**, pick the repeat days, turn on **Auto repeat** and choose the interval.
4. Open **Settings > Reliability checklist** and fix every row that says Fix (exact alarms, full-screen alerts, battery optimisation). On some brands, also allow auto-start.
5. When the alarm rings, swipe once to silence it. It rings again after your interval. Open Echo and tap **Turn off ringing alarm** to end it. Expected result: the alarm stops, and a repeating alarm is still on for its next day.

## Decisions and trade-offs
| Decision | Over | Because |
|---|---|---|
| Skip a single ring from the banner | Toggling the alarm off and back on every day | An auto-repeat alarm only stopped when toggled off, which also switched off the weekday schedule, so it had to be switched back on each evening. |
| Ending needs unlock, open the app, one button | A puzzle or challenge to end the alarm | In my own use that effort was enough to wake me fully. A puzzle adds friction without more benefit. |
| Ring screen opens as a normal screen | A full-screen overlay that stays on top | Home and Back should leave the ring screen while the alarm keeps ringing. The overlay is kept only as a fallback. |
| Compact notification when busy | Always taking over the screen | A full-screen takeover during a call or a full-screen app is intrusive. |
| Delay moves only the coming ring | Shifting the alarm's time | Moving the alarm would change every future day. |

**What I left out on purpose**
- Puzzles or challenges to end the alarm.
- Accounts and cloud sync: Echo has no internet permission and never will.
- Date reminders and one-tap quick alarms: both were built, then removed. Date reminders work best with calendar apps, which goes beyond Echo's scope. When you create a new alarm, it uses quick alarm defaults, so a dedicated flow for it was deliberately made redundant.

## Known limits
- Tested on one phone (Samsung SM-S918B). Other brands' battery managers may stop alarms; the Reliability checklist in Settings helps.
- Detecting a full-screen app or an open keyboard from another app is best effort. Keyboard detection did not work on my phone, so the pop-up appears. Calls, VoIP calls, microphone use, casting and car mode are detected. Screen recording on its own is not.
- On Android 14 and later the "full-screen notifications" permission may be off for apps installed from an APK. Echo asks for it, and Settings has a shortcut.
- The live status-bar chip for the timer and stopwatch is requested on Android 16 and later; older versions show an ordinary ongoing notification.
- A running timer may appear as the "next alarm" on the lock screen, because it uses the same exact-alarm mechanism as alarms.
- A backup does not include a ringing alarm, the running timer or the stopwatch. A custom sound that is missing on the new phone falls back to the default alarm tone.

## Privacy and data
- Alarms, settings and timer state are stored on the phone only.
- Echo has no internet permission, no accounts, no analytics and no third-party SDKs (only AndroidX libraries). Backups are JSON files you save wherever you choose.
- Android's own device backup is allowed by the app, so if you use Google's backup, app data may be included.

<details><summary>Permissions and why</summary>

Notifications (ringing, 15-minute notice, bedtime reminder); exact alarms (ring on the minute); full-screen notifications (show the ring screen on the lock screen); display over other apps (open the ring screen from the background); foreground service for sound (keep ringing); boot completed (re-arm alarms after a restart); vibrate; wake lock; ignore battery optimisation (stop Android restricting alarms); promoted notifications (status-bar chip on Android 16).

</details>

## Evidence
I have been daily driving the app for my mornings regularly since 16-October-2026. The alarms have rung reliably through low battery mode, reboots, etc.

## Version history
Latest: **v1.6.0** (2026-10-29). Full detail in [CHANGELOG.md](CHANGELOG.md) and [Releases](../../releases).

| Version | Date | What changed for the user |
|---|---|---|
| v0.1.0 | 2026-10-15 | First build: alarms with repeat days, snooze and auto-repeat, a ringing screen, restart handling |
| v0.2.0 | 2026-10-16 | Animated screens, lock-screen ring fix, floating + button |
| v0.4.0 | 2026-10-17 | Duplicate alarms, warning before deleting, 10:30 pm bedtime reminder |
| v1.0.0 | 2026-10-23 | Turn off upcoming alarm instance, full-screen pop-up, compact notification when busy (shipped with build errors, fixed in v1.1.1) |
| v1.3.0 | 2026-10-25 | Banner shows the ringing alarm with a button to end it |
| v1.6.0 | 2026-10-29 | Renamed Echo; the bedtime notification clears itself |

Earlier versions are archived builds restored from local backups and uploaded to GitHub recently; the source at each tag is the repository snapshot at upload, not the original code for that version. Dates are taken from the changelog.

## Feedback
Report problems or ideas in [Issues](../../issues). Useful to include: your phone model and Android version, the alarm's repeat and auto-repeat or snooze settings, whether every Reliability checklist row says OK, and what happened compared with what you expected.

## How this was built
I designed the problem, the scope and the trade-offs, directed the work feature by feature, and tested each release on my own phone while using it daily. Claude wrote the Kotlin and Jetpack Compose implementation.

## Credits
- Interface reference: the Samsung Clock app and Mihon.
- Feature reference: the Repeat Alarm app on Google Play, which has the behaviour but lacking modern interface.
- Built with AndroidX libraries: Jetpack Compose, Room, DataStore and Glance.

## Licence
MIT. See [LICENSE](LICENSE). Copyright (c) 2026 dvynsh3.
