# Study plan tracker

A single-page study schedule for a 31-day exam-prep period (18 December 2026 to 17 January 2027), in Egyptian Arabic, right to left, on a dark theme. One card per day, each day's subjects as individual items you tick off, with counters that update as you go.

It is one self-contained `index.html`: no build step, no dependencies, no server, no network requests.

## Run it

Open `index.html` in any modern browser. Double-clicking the file is enough. Nothing is installed and nothing is sent anywhere.

## What is on the page

- **Next exam** - the coming exam with a countdown in days.
- **Progress** - percentage of items done, percentage of days fully done, and days until the next exam.
- **Subject progress** - a bar per subject with the fraction and the percentage.
- **Schedule** - 31 day cards, oldest first. Exam days are marked with an amber edge and an "exam" badge, and hold two items: a final review and the exam itself.

A day counts as complete when every item in it is ticked.

## How ticking works

Ticks are saved in the browser's `localStorage` under the key `study-plan-progress-v1`, as a small map of item id to `true`. That means:

- progress survives closing the page, reloading, and restarting the browser;
- progress is per browser and per device, and it does not sync anywhere;
- clearing the site's data (or the browser's) resets the page to zero;
- nothing is sent to a server, because there is no server.

If `localStorage` is blocked, the page still works, but ticks last only until you close it.

## Editing the plan

All content is data. Near the bottom of `index.html` there is a `<script>` block starting with `const DATA = {...}` holding two arrays:

- `subjects` - `key`, `short` (chip label), `full` (full name), `rank`;
- `days` - one entry per day: `date` (`YYYY-MM-DD`), `label`, `weekday`, `exam` (subject key or `null`), and `items` with `id`, `label`, `title`, `subject`, `kind`.

Item ids are what get stored, so keep them stable if you edit the plan and want existing ticks to keep matching. Adding or removing days needs no other change: counters, the countdown and the subject bars all derive from the data.

## Tech

Plain HTML, CSS and vanilla JavaScript. No framework, no bundler, no external fonts or assets - type is the system font stack, so Arabic renders with whatever the device provides. Dates are compared against the device clock, which drives the "today" highlight and the exam countdown.

## Notes

- The interface text is Egyptian Arabic colloquial; the code comments are minimal and in Arabic.
- Layout is responsive: single column on phones, two columns of day cards from 880px up.

## About this project

AI-assisted build: the owner defined the requirements, structure, and study plan, and tested the result.
