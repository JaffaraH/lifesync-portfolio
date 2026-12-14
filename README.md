<div align="center">

<img src="screenshots/welcome.png" width="300" alt="The LifeSync welcome page: You have one day. Fit your habits around your commute.">

# LifeSync

**You have one day. LifeSync fits your goals, habits and to-dos into it.**

Your calendar, your to-dos and your goals on one timeline, with your free time marked,
so you always know what to do next.

[**Try it at lifesync.ink**](https://lifesync.ink) · Free to use · Works on your phone

</div>

---

## The idea

Most people juggle three apps: a calendar for where they have to be, a to-do list for what they
have to do, and a habit or goal tracker for who they want to become. None of them knows about the
other two, so a to-do list happily asks for four hours on a day that only has one free.

LifeSync puts all three on **one day**. It sees the gaps between your classes, shifts and meetings,
and helps you put the right thing in them. When the day changes (a class runs late, you're tired,
you finish early), it re-plans the rest of the day with you, and nothing moves without your OK.

<p align="center">
  <img src="screenshots/today.png" width="240" alt="Today: the Next card says what to do now and whether you are on track">
  &nbsp;
  <img src="screenshots/timeline.png" width="240" alt="Today's timeline: work, a study group, a call, the dentist and a workout, with free time marked">
  &nbsp;
  <img src="screenshots/classplan.png" width="240" alt="A class page: do this next, how many chapters are solid, and every deadline with whether you are on track">
</p>
<p align="center"><sub>Today: what to do next · the day as one timeline, free time marked · a class and its deadlines</sub></p>

## What it does

**Your day, on one timeline**
- Calendar events, your weekly schedule (classes, work), tasks and habits are drawn on one day.
- Free time is marked ("45m free · Tap to add"), and one tap fills it.
- **Update day:** say what ran late or what time you lost. LifeSync shows exactly what would move,
  you apply it, and one Undo puts everything back. Your calendar events never move.
- Google Calendar connects, so the day you see is the day you actually have.

**A plan for every deadline**
- Add an exam, quiz or project and the topics it covers. You set how long each topic takes you
  and the order, and you pick the review-only days before it.
- If the time doesn't fit, LifeSync says so in your own numbers ("you would need about 4 h a day")
  and lets you choose what to change. It never quietly cuts anything.
- **Do this next** puts one thing on the first screen. **I feel stuck. Start small** gives three
  tiny steps and a 10-minute start.
- After each session the app answers back: the minutes, how each topic moved, and whether you
  are on track.
- Paste a syllabus and it finds the chapters and the quiz, homework and exam dates. This runs on
  the phone with plain rules: no AI, and nothing is sent anywhere.

**Goals, habits and to-dos**
- Goals with parts (a semester with its classes, a job search with its steps) and rings that fill
  as you log.
- Habits with a weekly rhythm, not a fixed finish line.
- To-dos grouped by when they're due, with bulk move, done and delete, and Undo everywhere.

**Focus Room**
- A calm place to work on a task, a habit or nothing at all: painted scenes, rain and water
  sounds, a mixer, and Open, 25/5, 50/10 or your own timer. Free for everyone.

**AI where it helps (LifeSync Plus)**
- Type everything on your mind and get it sorted into tasks.
- Plan my day: a proposed schedule you approve or change.
- Capture an event from a link, a screenshot, a QR code or a flyer.
- Every AI result is shown for review before anything is saved. The free plan is the whole manual
  app. Plus adds AI, with a capped monthly allowance per account so costs stay predictable.

<p align="center">
  <img src="screenshots/tasks.png" width="200" alt="Tasks: deadlines, overdue and today">
  &nbsp;
  <img src="screenshots/goals.png" width="200" alt="Goals with a progress ring">
  &nbsp;
  <img src="screenshots/room.png" width="200" alt="The Focus Room with a rainy window scene and timer styles">
  &nbsp;
  <img src="screenshots/today-light.png" width="200" alt="Today in light mode">
</p>
<p align="center"><sub>Tasks · Goals · Focus Room · light mode</sub></p>

<p align="center">
  <img src="screenshots/desktop.png" width="820" alt="LifeSync on a laptop: the sidebar with Today, Week, Tasks, Focus, Goals, Analytics and Me, and the Today page">
</p>
<p align="center"><sub>The same app on a laptop</sub></p>

## How it's built

<p align="center">
  <img src="docs/architecture.svg" width="900" alt="Architecture: the React app on Vercel signs in with Firebase and calls a FastAPI server on Google Cloud Run with an ID token. The server checks the token, rate limits per user and scopes every query to that user, then uses MongoDB Atlas, Gemini 2.5 Flash on Vertex AI, and Google Calendar.">
</p>

| Part | Tools |
|---|---|
| App | React 19, Vite, Tailwind CSS 4, React Router 7, installable PWA (Workbox), Lucide icons |
| Sign-in | Firebase Authentication (Google and email) |
| Server | FastAPI (Python, async), Motor for MongoDB, on Google Cloud Run |
| Data | MongoDB Atlas |
| AI | Gemini 2.5 Flash through Vertex AI |
| Calendar | Google Calendar API |
| Hosting and monitoring | Vercel (app), Cloud Run (server), Sentry (errors) |
| Tests | Vitest, pytest, Playwright screen checks on made-up data |

## Engineering choices worth a look

**Security first, because it's a live app with real people's days in it**
- The app never talks to the database, the AI or the calendar directly. Only the server does,
  after it has checked who you are.
- Each person's data is only ever read or changed on their own behalf, and the server never takes
  the app's word for who someone is.
- Limits on every part of the server, so no single account can overload it or run up AI costs.
- Private by default: task text, notes and emails are never written to logs. Export my data and
  Delete my account cover everything.

**A design system with rules that tests enforce**
- One theme in dark and light, colors only from shared design tokens (a test enforces it),
  tuned to meet WCAG AA contrast.
- Tap areas are audited so they only get better.

**Calm, honest wording is part of the product**
- Tasks that slipped past their day are "carried over" in calm words, not flagged as failures.
- The app celebrates effort and never judges a result. A test checks the wording after a session.

**Fast on a phone**
- Each screen downloads only its own code, and heavy parts load only when opened.
- A size budget is checked on every build, so the app can't quietly grow.

**Tested like a product, not a project**
- About 1,300 app tests and 400 server tests run before anything ships.
- The real screens are checked automatically in a browser with made-up data. The screenshots on
  this page come from those runs: a made-up person ("Alex"), no real account, no real data.

## Status

LifeSync is live at [lifesync.ink](https://lifesync.ink). Next: the iPhone app (the same app
wrapped with Capacitor, with Sign in with Apple and push reminders), faster to-dos, and routines.
