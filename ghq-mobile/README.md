# Good Habits Quest — a habit tracker that plays like a role-playing game

**Android and iOS app, in development** · React Native · Expo · TypeScript · SQLite · Drizzle ORM

Good Habits Quest (GHQ) is a habit tracker that turns habits and goals into a light role-playing game: completing a quest earns experience, coins and stat points, missing one costs health, and big goals become bosses to defeat. It works fully offline, with no account and no server: every piece of data stays on the phone.

It is a personal project by Claudio De Francesco, meant to be published on the app stores. He defined the product, wrote the game rules, ran the research, followed every single step and approved the result. For the parts outside his expertise he worked with AI tools: Claude Code for the mobile logic and Claude Design for the visual design.

## The brief

- **Three kinds of user,** from the preliminary research:
  - **The procrastinator:** struggles to start, has already given up on other apps. Needs few clear priorities, immediate rewards and penalties that do not discourage.
  - **The RPG fan:** wants a game reason to come back. Needs bosses, a companion, strong themes and visible progress.
  - **The minimalist:** wants to track habits without the game getting in the way. Needs a plain theme, clear statistics and no noise.
- **Offline first.** Every core feature works without a network, with no server and no running costs.
- **Privacy.** No mandatory account, no tracking, no advertising SDKs. Data leaves the phone only towards the user's own cloud backup.
- **No social features, no AI, no ads.** Any future monetisation would be cosmetic only: progress is never for sale.
- **One structure, six looks.** Arcade, Fantasy, Cyberpunk, Lovecraft, Minimal light and Minimal dark change palette, fonts, companion and vocabulary, never the features.
- **Targets set from the start:** a cold start under two seconds on a mid-range phone, visible feedback within 300 ms of a tap, text contrast of at least 4.5:1 in every theme, touch areas of at least 44 px, screen reader labels and a reduce-motion option.

## The solution

```
screen (Expo Router) ──calls──▶ repository action
                                   │  asks the rules for the changes (pure functions)
                                   │  opens ONE transaction
                                   ├──▶ state tables      (SQLite on the phone)
                                   └──▶ events log        (append-only)
                                              │
                                              └─ rebuild the state · undo any action
after the screen has updated:
   reminders · widgets · Live Activity · health sync · badges   (deferred, coalesced)
background tasks (notification actions, health, backup) ──▶ same repository actions
```

**Game rules as pure functions.** Every rule of the game is plain TypeScript with no React, no Expo and no database, so it can be tested without a phone. The clock and the time zone are passed in, never read from the system, and every number of the game lives in one configuration file.

**One action, one transaction, one event.** Screens never write to the database. They call a repository action, which asks the rules what changes, writes the state and appends an event to an append-only log, all in a single transaction. The hero's state always equals the sum of the log, so it can be rebuilt from scratch and any action can be undone.

**The same code in the app and in the tests.** Repositories receive the database as a parameter, typed so that it works with the phone's SQLite and with an in-memory database in the tests.

## Key decisions

| Decision | Why |
| --- | --- |
| **React Native with Expo** | One codebase for Android and iOS, built in the cloud, so no Mac is needed for development. |
| **Everything on the phone, SQLite with Drizzle** | Offline by design, no server to run or pay for, nothing to breach centrally. Typed queries and migrations generated from the schema. |
| **Append-only event log** | Undo, full rebuild of the hero and statistics all come from the same history, with no separate bookkeeping. |
| **Idempotent actions** | A double tap, a repeated notification or a widget tap never completes the same quest twice. |
| **Every game value in one file** | Rewards, penalties and limits can be tuned in one place without touching the logic. |
| **Decisions written down, rules never invented** | The game rules come from approved documents. When a rule was missing, the gap was recorded and decided explicitly, and each decision is kept in a numbered list with its date. |
| **Small tasks, one at a time** | The work was split into 97 small tasks, each with its own tests and journal entry, so every step could be checked and approved. |
| **A single task always has a due date** | Anything without a date is a habit with a frequency. This keeps "Today" honest and makes overdue tasks unambiguous. It replaced an earlier rule that let undated tasks sit in Today forever. |
| **A forgotten completion gives only stat points** | Fixing the record of a past day stays possible, but adding completions after the fact never pays in experience or coins, so the game cannot be farmed. |
| **Deleting a goal is logical** | A deleted boss disappears from every screen, but the damage dealt and the rewards already earned stay in the history. |
| **Instant feedback first, background work after** | After a tap only the action and the visible state run before the screen updates. Reminders, widgets, the Live Activity, health sync and badges run right after, merged into one run when several taps come in a row. |
| **One busy state for the whole app** | While an action runs the tapped control shows a loader and other actions wait, so double taps cannot open a screen twice or complete twice. Errors always release the lock and show a plain notice. |
| **Days are closed whenever needed** | Streaks, health and boss deadlines are settled when the app returns to the foreground and inside background tasks, not only at a cold start, so a phone left with the app open for days still plays fair. |
| **Two languages at first, more later** | Italian and English are offered now. German, French and Spanish are already in the code but hidden until their texts are reviewed. More languages will follow after the store release, once real usage and feedback show where the audience is. |
| **Companion gifts postponed** | The first design of gifts for the companion was built, then set aside for a redesign with more items and a different use, rather than shipping a weak version. |

## Features

**The game**
- **Quests:** daily habits, fixed weekdays, "N times a week", every N days, monthly and yearly; measurable goals (litres, pages, steps…) and timed ones with a timer; single tasks with a due date and an optional time.
- **Hero:** levels up to 50 with a title every five levels, six stats, day streaks, health that drops when planned quests are missed, an "exhausted" state.
- **Plan of the day:** up to three priorities, with a bonus for completing the plan and for a full day.
- **Bosses:** big goals split into steps; every linked quest damages the boss. Deadlines, a trophy hall, a main quest and chains of goals.
- **Companion:** hatches with the first completion, grows with the hero, has a mood based on recent days and tells a short story in the morning and in the evening summary.
- **Shop and rewards:** potions and streak shields bought with coins, and personal real-life rewards with fixed prices.
- **Badges** with coins by difficulty.

**Every day**
- **Today screen** with quick completion, undo, "skip today" with a reason and a weekly limit.
- **Reminders** with Complete and Snooze actions that work without opening the app, quiet hours, an evening summary, a weekly recap and a gentle recall after three days of absence.
- **General pause** for holidays or illness: no health lost, no penalties, deadlines moved forward.
- **Home screen widgets** (small and medium) and a timer Live Activity on iPhone.
- **Health data:** steps, active minutes and sleep can complete measurable quests automatically (Health Connect on Android, Apple Health on iPhone).

**Insight and control**
- **Statistics:** per-quest trends, a yearly heatmap, a full quest log with filters, stat trends.
- **Backup and restore** to the user's own iCloud or Google Drive, automatic or on demand, and CSV export.
- **Essential mode** that hides health, coins and bosses for those who want plain tracking.
- **Accessibility:** screen reader labels, large text layouts, reduce motion, a colour-blind palette.
- **Six themes** and a guided first launch with suggested quests.

## Security

The app is designed so that there is as little as possible to attack or leak:

- **No backend:** no server, no account, no API keys of its own. There is nothing central to breach.
- **Data stays on the phone** in a local database. It leaves only towards the user's own cloud storage, chosen and started by the user.
- **No tracking:** no analytics and no advertising SDKs. Cloud backup and health data are used only when the user turns them on.
- **Safe data changes:**
  - every change happens in one transaction, so a failure leaves the state as it was;
  - the database is copied before every schema migration, and the copy is put back if the migration fails;
  - every action carries a key, so the same request is never applied twice.
- **Deliberate deletion:** wiping all data requires an explicit confirmation and also clears notifications and widgets.
- **Failures are contained:** a failed action shows a plain notice and leaves the data unchanged.

## Quality

- **Tests:** 2,106 automated tests in 149 suites with Jest and React Native Testing Library, all passing. The database runs in memory, with a fake clock, so time-based rules are tested across day changes, time zones and daylight saving time.
- **Coverage:** 91.7% of lines overall and 99.4% of the game rules.
- **Continuous integration:** type checking, linting and the full test suite run on every push and pull request with GitHub Actions, with an automated code review on every pull request.
- **Architecture enforced by the linter:** the game rules cannot import React, Expo or the database, and screens cannot import the database schema.
- **Performance tests:** a benchmark builds up to three years of simulated history to keep the statistics and the quest log fast as data grows.
- **End-to-end flows:** seven Maestro flows cover first launch, completing and undoing, creating a quest, defeating a boss, buying a potion, changing theme and language, and deleting all data. They run on a device, not in CI.
- **TypeScript in strict mode** everywhere.

## Stack

| Area | Tools |
| --- | --- |
| App | React Native, Expo SDK 58, Expo Router, TypeScript (strict) |
| State and data | Zustand, SQLite (expo-sqlite), Drizzle ORM, Zod |
| Device | expo-notifications and background tasks, expo-widgets (widgets and Live Activity), Health Connect and Apple HealthKit, iCloud and Google Drive backup |
| UI | react-native-reanimated, react-native-svg, i18next with per-theme vocabulary |
| Quality | Jest, React Native Testing Library, Maestro, ESLint, Prettier, GitHub Actions |
| Design | Claude Design for themes, screens and graphics |
| Development | Claude Code, directed task by task |

## Status

In development since November 2026. All the planned work is done except one feature set aside for a redesign: 96 of 97 tasks. The app has been tested on an Android phone with a release build; iPhone testing is next. Then come the review of draft content, the store release and, with real users, more languages.
