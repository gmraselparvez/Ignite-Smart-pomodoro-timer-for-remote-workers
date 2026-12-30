# Changelog

All notable changes to Ignite. This project loosely follows [Semantic Versioning](https://semver.org/).

## [Windows 1.6 beta] — 2026-12-30
**Changed**
- **One Report page.** Reports is now part of Report. Switch between entries, a summary with earnings, and hours by week, and the dates and project you picked stay the same.
- Report can show one client, and Summary and By week can show any day, week or month.
- **Export** has everything in one menu: entries or the summary, as a PDF or a spreadsheet.

## [5.8] — 2026-12-30
**Changed**
- **One Report page.** Reports is now part of Report. Switch between entries, a summary with earnings, and hours by week, and the dates and project you picked stay the same.
- Report can show one client, and Summary and By week can show any day, week or month.
- **Export** has everything in one menu: entries or the summary, as a PDF or a spreadsheet.

## [Windows 1.5 beta] — 2026-12-30
**Added**
- **Report page.** See everything you tracked by day, week, month or any dates, and search it or show one project. Change an entry where it stands: its task, project, note, start, end or length. You can also duplicate, delete or add time.
- **Save the report as a PDF**, with the days, project and search you have on screen.
- Time can have a note, and can move to another task.

**Changed**
- White text on orange buttons.

**Fixed**
- Buttons, fields and headings line up on every page.

## [5.7] — 2026-12-30
**Added**
- **Report page.** See everything you tracked by day, week, month or any dates, and search it or show one project. Change an entry where it stands: its task, project, note, start, end or length. You can also duplicate, delete or add time.
- **Save the report as a PDF**, with the days, project and search you have on screen.
- Time can have a note, and can move to another task.

**Changed**
- White text on orange buttons.

**Fixed**
- Buttons, fields and headings line up on every page.

## [Windows 1.4 beta] — 2026-12-30
**Changed**
- **Start and end times.** Tracked time now has a start and an end, and you can edit both. The length follows.
- **New calendar** for picking dates. Choose a day and it closes.
- Welcome steps are only for new users, so they're no longer in Settings.

**Fixed**
- Entries shorter than a minute can be edited.

## [5.6] — 2026-12-30
**Changed**
- **Start and end times.** Tracked time now has a start and an end, and you can edit both. The length follows.
- **New calendar** for picking dates. Choose a day and it closes.
- Welcome steps are only for new users, so they're no longer in Settings.

**Fixed**
- Installing a new version no longer signs you out of sync.
- Entries shorter than a minute can be edited.

## [Windows 1.3 beta] — 2026-12-30
- **Updates from inside the app.** Ignite tells you when a new version is ready, shows what changed, and installs it when you press **Update and restart**. A running session is saved first, and you stay signed in. See Settings → Updates.

## [5.5] — 2026-12-30
**Added**
- **Updates from inside the app.** Ignite tells you when a new version is ready, shows what changed, and installs it when you press **Update and restart**. A running session is saved first, and you stay signed in. See Settings → Updates.

## [Windows 1.2 beta] — 2026-12-29
- **Sync with your other computers**, Mac or Windows, with Google or a code sent to your email. It's optional.
- **Welcome steps** for new users.

## [5.4] — 2026-12-29
**Added**
- **Sync between computers.** Sign in with Google or a code sent to your email, and your clients, projects, tasks, time, meetings, invoices and settings stay the same on your Macs and PCs. It's optional: without an account, everything stays on your Mac. Meeting transcripts sync only if you turn that on, and your API key, blocked apps and work apps never leave your Mac. See Settings → Sync.
- **Welcome steps** for new users: a work rhythm, a first task and reminders. Open them again from Settings → General.
- **New task from the pop-ups.** The work app prompt and the menu bar window can add a task and start on it.

**Changed**
- The menu bar icon is a stopwatch. It shows a play sign when no timer is running, and fills up while one is.

**Fixed**
- Quitting Ignite with a timer running or paused lost that session. It's now saved.
- If Ignite is forced to close, for example by a crash or a power cut, the session is added the next time you open it. At most about the last 20 seconds are lost.
- In reports, a task with no project and no rate of its own could be charged at another task's rate. It now earns nothing until you give it a rate or a project.
- The Ocean waves and Fireplace sounds were distorted.

## [Windows 1.1 beta] — 2026-12-28
The first public version of Ignite for Windows, with the timer, projects, clients, tasks, breaks, blocking, the work app prompt, meeting notes, reports, invoices and backups. Transcription and minutes are free and run on your PC.

## [5.3] — 2026-12-28
**Added**
- **Work app prompt.** When you work in an app like Figma, Xcode or CapCut and no timer is running, Ignite asks if you want to start it, with a popup or a notification. Choose the apps and how often it asks in Settings → Work apps.
- **Free AI meeting minutes.** On macOS 26 or later with Apple Intelligence, your Mac writes the minutes itself, with no API key and no cost. The Anthropic API is still there if you prefer it.
- The notes panel shows what it's hearing while you record.

**Changed**
- The menu bar icon is now an analog clock showing the current time.
- Recording uses Apple's newer long-form transcription on macOS 26 or later, which handles long calls and pauses better.

**Fixed**
- Pressing Stop recording before Save notes lost the transcript.
- On long calls or after a pause, earlier parts of a transcript could be lost.
- Closing the notes panel from its title bar left the microphone on. The panel now closes with Not now or Save notes.
- A second call could replace notes you hadn't saved yet.
- Recording stopped when headphones were plugged in or taken out.
- The three-dot button in the menu bar window was smaller than the buttons beside it.

## [5.2] — 2026-12-26
**Added**
- Guided breaks: the Ignite ember acts out two to six short moves, with a cue and a countdown for each. The rest of the break is free time.
- Breathing as a new wellness topic, and new moves: rest your eyes under your palms, loosen your jaw, refill your glass.
- An optional chime when a move is done, so you can look away or close your eyes.
- **Try a break** in Settings → Wellness. It isn't timed or saved.
- Choose how often you're reminded to move while you focus: every 20, 30, 45 or 60 minutes.

**Changed**
- The Wellness page shows each topic as a picture you can switch on or off.
- Moves change from break to break instead of repeating at random.

## [5.1]
- A task's own rate is now used in reports, Today and invoices. Tasks without one use the project rate, as before. Invoices you already made keep their amounts.
- Reports show what each task earned, and its rate when that differs from the project's.
- Invoice PDFs list each task's rate and amount when a project has more than one rate.
- Fixed: report PDFs could show a fixed price in the wrong currency when projects used different ones.

## [5.0.1]
- Fixed: fixed-price work was counted twice in Reports and Today. The price now counts once, on the day the task is completed.
- Fixed: invoices billed the hours of unfinished fixed-price tasks, and the full price again later. They are now left out until the task is completed, and the New invoice window lists what was left out.
- Fixed: a task in a fixed-price project had no place to enter its price.
- Fixed: the daily earnings chart left out fixed prices.

## [5.0]
Every screen has been redesigned. Your existing data opens in the new version.

**Changed**
- One timer everywhere: the current task and the clock sit at the top of every page, so you can start, pause, switch task and finish from anywhere.
- **Today** replaces Overview: focused time, a timeline of the day, what is up next, and overdue invoices.
- Tasks are grouped by due date, project, priority or status, with quick add, search and filters.
- Reports have Summary, Entries and By week views, and one Export menu.
- Invoices open next to a live page preview.
- Settings are split into nine short pages with plain descriptions.
- The break screen, menu bar and meeting notes panel follow the same design.
- Light and dark mode are both designed, and you can fix the app to either one.
- Fields and menus have visible labels that VoiceOver also reads.
- "Finish" saves the time and starts the break. "Stop and save, no break" and "Discard this time" are in the timer's options menu.

**Added**
- Back up everything to a file and restore it, under Settings → Backup. A safety copy is made before each restore.
- CSV export of every time entry, next to the summary CSV.
- A confirmation before anything is deleted or tracked time is discarded.

**Fixed**
- Invoice numbers could repeat after an invoice was deleted.
- Amounts in different currencies were added together. They are now shown separately, and a new invoice asks for one currency.
- Reports included one day too many in the per-day chart.

## [3.8 – 4.1]
- Fixed the crashes in Reports, most often with "Last month". One cause was time left behind by deleted tasks, which is now cleaned up.

## [3.7]
- Report date filters now show only the time inside the chosen range. Before, they showed all-time totals.
- Fixed a crash when choosing "Last month".

## [3.6]
- Reports have three views: a summary, a list of time entries, and a project-by-week grid.
- Edit the length and date of any time entry. Totals, reports and invoices follow.
- A task's target time takes hours and minutes instead of only minutes.

## [3.5]
- The Invoices page shows what is outstanding, overdue and paid.
- Mark invoices as Draft, Sent or Paid. Unpaid invoices past their due date are flagged as Overdue.
- Status badges on every invoice, and a filter.

## [3.4] — 2026-07-06
- Overview stat cards now have a fixed height, so cards with two-line titles no longer change height when the window is resized.
  
## [3.3]
- Widened the menu-bar popover so task names have more room before truncating.

## [3.2]
- Increased font sizes app-wide for readability — small text gets the biggest bump; the large timer display is unchanged.

## [3.1]
- Schedule times are now typeable HH:MM fields instead of stepper-only.
- Settings controls share one consistent right-aligned column.

## [3.0]
- Scheduled blocking redesigned: day selector on its own row; compact time fields replace the long time dropdown.

## [2.x]
- Consistent native-style dropdowns across Tasks, Reports, and Settings.
- Version label now reflects the real app version.
- Reports & Invoices unified: project grouping, a shared "show task time" toggle, and A4 export.
- Report PDF now includes the bar and pie charts.
- Invoice layout reworked: Description / Hours / Rate / Amount, grouped by project with transparent billing.
- Distinct categorical chart colors.
- Pill-shaped buttons with hover and pressed states throughout.

## [1.x]
- Initial Ignite release: Pomodoro + manual timer, tasks/projects/clients, smart breaks,
  wellness reminders, distraction blocking, automatic meeting detection with AI minutes,
  reports, invoices, premium settings, local persistence, app and menu-bar icons, and
  launch-at-login.

---

_Tip: each GitHub Release also lists what changed in that specific version._
