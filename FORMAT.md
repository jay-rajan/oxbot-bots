# Bot file format

Each `.md` file in `bots/` is one ready-made bot that families can add from
**Explore bots** in oxbot. Every oxbot home downloads this folder now and then
and keeps a copy, so a change here reaches every family's Explore. A family
can also keep their own files in the `catalog` folder of oxbot's data on their
home computer; one there with the same name replaces the one here.

The file's name (without `.md`) is the bot's key. The file has a short header
between `+++` lines, then three sections:

```markdown
+++
name = "Homework Tutor"          # what it's called (changeable when adding)
kind = "School"                  # its shelf: School, Learning, Home, Health, Fun or Work
blurb = "One line for its card."
uses = ["photos", "files"]       # what it uses (below)
view = "Plan"                    # optional: its own page beside its chat
+++

## What it does

- One step per line, in plain words.

## It asks first

- What it needs to know to fit this family.

## Instructions

What the bot starts with: everything under this heading, as written.
The person can read and change it before adding the bot.
```

A bot with a `view` gets a page beside its chat, with a switch between the
page and the chat (like the Calendar's List and Chat). The bot keeps the page
itself, in its folder, one of two ways:

- **A layout** (`view.json`): the app draws it. Say in the instructions
  "Your X page uses the *calendar|plan|trail|checklist|cards|reader* layout
  (view.json)" and what goes where; the bot is given the file's full shape
  (`PAGE_DATA` in oxbot's `crates/oxbot-core/src/prompt.rs`, read by the
  app's `screens/BotPage/page.ts`).
  - **calendar**: a month of days with totals against a target (Calorie Tracker)
  - **plan**: a week of days with tick boxes (AI Study Planner)
  - **trail**: a breadcrumb of steps, a timeline of stops (Trip Planner)
  - **checklist**: tick, add, clear done, clear all (Home Organizer)
  - **cards**: groups of cards with a status, in tabs (Insurance Claims)
  - **reader**: a story in pages, words to sound out (Bedtime Stories)

  The app ticks and clears items in the file itself; a button says its
  words to the bot in its chat.
- **Markdown** (`view.md`): shown as written, for anything else.

What `uses` can say:

| Value | Shown as |
|---|---|
| `web` | Browses the web |
| `photos` | Reads photos |
| `schedule` | Runs on a schedule |
| `accounts` | Uses your signed-in sites |
| `files` | Keeps notes |
| `calendar` | Adds to the Calendar |
| `groceries` | Adds to Groceries |
| `records` | Files in Records |

Write instructions for any family: no names, schools, addresses or accounts.
What's personal, the bot finds out or assumes, and asks only what it must (list it under "It asks first").
A bot never buys, books, posts or messages anyone without an explicit yes.
