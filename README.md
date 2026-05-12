# timebetween

A dark-mode, single-file web app that instantly calculates the time between any two moments across 9 units — from seconds to moon cycles.

---

## Features

- **9 calculated units** — Seconds, Minutes, Hours, Days, Weeks, Weekends, Months, Years, and Moon Cycles
- **Real-time updates** — results recalculate instantly as you change either date, no button needed
- **Human-readable summary** — a pill above the results shows the gap as "X yrs, Y mos, Z days"
- **Swap button** — flip start and end dates in one click
- **Past-date support** — works in both directions; past dates are flagged visually
- **Zero dependencies** — one `.html` file, no frameworks, no build step

## Usage

1. Open `date-calculator.html` in any modern browser
2. Set your **Start** and **End** date/times — defaults to now and 30 days from now
3. Results update live as you type

## Calculations

| Unit | Method |
|---|---|
| Seconds | `diffMs / 1000` |
| Minutes | `diffMs / 60,000` |
| Hours | `diffMs / 3,600,000` |
| Days | `diffMs / 86,400,000` |
| Weeks | `days / 7` |
| Weekends | Day-by-day count of Saturdays and Sundays |
| Months | Calendar-aware (year/month delta + fractional day remainder) |
| Years | `months / 12` |
| Moon Cycles | `days / 29.53059` (synodic period) |

All values are shown as decimals for precision, with a whole-number breakdown shown beneath each card.

## Design

- **Colour scheme** — `#131313` background, `#68df6c` green for time-based units, `#71aefe` blue for calendar-based units
- **Typography** — Syne (headings) + DM Mono (numbers and labels)
- **Responsive** — fluid grid, mobile-first, tested from 320 px upward
- **Touch-friendly** — all interactive targets are at least 48 × 48 px

## Technical

- Pure HTML5 / CSS3 / vanilla JavaScript
- No external dependencies (Google Fonts are the sole remote resource)
- Embedded `<style>` and `<script>` — single file, fully self-contained
- Uses CSS custom properties for theming
- `color-scheme: dark` applied to native date/time pickers
