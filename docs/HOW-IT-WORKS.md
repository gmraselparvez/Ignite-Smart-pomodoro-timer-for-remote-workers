# How Ignite Works

A walkthrough of the app's flow, from starting a session to sending an invoice. It describes version 5.3.

---

## The basic loop

```
   Add a client  ->  Create a project  ->  Add tasks  ->  Focus on a task
                                                              |
                                                              v
        Invoice the client  <-  Review reports  <-  Time is tracked automatically
```

Ignite is built around one idea: **the time you focus becomes the reports and invoices you send.** You don't track time separately — focusing on a task *is* tracking it.

---

## 1. Set up your work

- **Clients** — the people or companies you work for (name, company, email, phone, billing address, currency).
- **Projects** — can belong to a client, and are billed hourly, at a fixed price, or not at all.
- **Tasks** — can belong to a project, with a priority, status, due date and target time. A task uses its project's billing unless you give it its own rate or fixed price.

Clients, Projects and Tasks each have their own page in the sidebar. Tasks can be grouped by due date, project, priority or status.

## 2. Focus and track

- Press **play on a task**, in the menu bar or the main window. The timer runs, and the time counts toward that task.
- The current task and the clock stay **at the top of every page**, so you can start, pause, switch task or finish from anywhere.
- **Switch tasks anytime** — Ignite saves the time so far and moves to the new task.
- **Finish** saves the time and starts the break. To save without a break, or to discard the time, open the timer's options menu.
- Prefer open-ended work? Use the **count-up timer**.
- Working in an app like Figma or Xcode without a timer? Ignite **asks if you want to start it**. Choose the apps, and a popup or a notification, in **Settings -> Work apps**.
- The menu bar shows a small **analog clock** with the current time, next to the countdown.
- Step away and Ignite notices you're idle. Idle time isn't billed, and the timer can pause until you come back.
- Need to correct something? Add, edit or delete **time entries**. Today, Reports and Invoices follow.

## 3. Take smart breaks

- When a focus session ends, a **break screen** appears, full screen or in a window.
- The Ignite ember guides you through **two to six short moves**, each with a cue and a countdown. The rest of the break is free time.
- Pick the kinds of moves you want in **Settings -> Wellness**: eyes, stretching, posture, breathing and water. **Try a break** shows you how it looks.
- You choose when breaks can be skipped: **any time**, **after 10 seconds**, or **never**.
- If you're **in a meeting** when a break is due, it waits until the meeting ends. You can also have it skipped, or shown anyway.

## 4. Stay focused with blocking

- Turn on **blocking** to hide chosen apps and close chosen Safari and Chrome tabs.
- Block **only what you list**, or allow **only what you list**.
- Blocking runs **while you focus**, on a **daily schedule**, or right away with **Block for 1 hour**. You can pause it for 5 minutes.

## 5. Capture meetings

- Ignite **notices when a call starts** (camera, microphone, or a call app in front).
- A small **floating panel** opens for people, notes and action items — it never steals focus from your call.
- Optionally **record & transcribe** your microphone. The sound itself is never saved. With headphones on, it hears only your side of the call.
- Afterward, press **Write minutes** to turn notes and transcript into a summary, key points, decisions, action items and follow-ups. It's free on macOS 26 or later with Apple Intelligence. You can also use your own Anthropic API key.
- Add any action item to your tasks in one click. Export the meeting to PDF.

## 6. Review your work

- **Today** shows your focused time, a timeline of the day, sessions, meeting time, earnings and streak. Below that are any overdue invoices, what is up next, and the last 14 days.
- **Reports** cover one project, one client or everything, for the dates you choose.
- Switch between **Summary**, **Entries** and **By week**.
- Export a **PDF** with charts, a **summary CSV**, or a **CSV of every entry**.

## 7. Get paid

- Create an **invoice** from tracked time:
  - **Hourly work** is time × the task's own rate, or the project's rate if the task has none.
  - **Fixed-price tasks** are billed once, when they are completed. Until then they are left out, and Ignite tells you which ones.
- Each new invoice uses **one currency**. If the time is in several, Ignite asks you to choose a client or project.
- Every field is **editable** — lines, hours, rates, tax, discount, notes and who it is billed to — next to a live preview.
- Add your **logo, business details and accent color** for branded invoices.
- Save an **A4 PDF** or print it, then mark the invoice as sent or paid. Unpaid invoices past their due date show as overdue.

---

## Where your data lives

Everything is stored locally on your Mac. **Settings -> Backup -> Show in Finder** opens the folder. There's no sign-in and no cloud sync. If you choose the Anthropic API for minutes instead, pressing **Write minutes** sends that meeting's notes, transcript, date and participants to Anthropic using your own API key. On macOS 14 and 15, Apple may process speech on its own servers for languages your Mac can't transcribe itself.

To keep a copy, choose **Save** in **Settings -> Backup**. You get one file with your clients, projects, tasks, time entries, meetings and invoices. It leaves out your settings, business details and API key. When you restore a backup, Ignite first saves a copy of your current data.
