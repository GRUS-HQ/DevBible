---
title: Date Edge Cases
description: Dates and calendar rules that break software, with a checklist to test in your own code.
category: fundamentals
tags:
  - dates
  - time
  - iso-8601
  - checklist
level: all
prerequisites: []
applies_to: language agnostic; Java and Python examples included
last_reviewed: 2026-12-28
sources:
  - ISO 8601, Date and time format
  - Python documentation, datetime.isocalendar
---

# Date edge cases

Dates are a frequent source of production incidents because most of the year every rule behaves normally. The failures cluster around year boundaries, leap years, daylight saving transitions and fixed-width integer limits. This document collects the cases worth testing and the calendar facts behind them.

## The calendar facts

- **ISO 8601 week year vs calendar year.** The ISO week date has its own year (`%G` in Python `strftime`, `YYYY` in Java `DateTimeFormatter`). Week 1 is the week containing the first Thursday of the Gregorian year, so late December and early January can belong to a different week-year than the calendar year. In 2026 there are 53 ISO weeks; Friday 1 January 2027 belongs to week 53 of 2026.
- **Week 53 is rare.** The last 53-week year was 2020 and the next is 2032. Code that assumes 52 weeks can run for years before anyone notices.
- **Day 366.** In a leap year, 31 December is day number 366 of the year.
- **Daylight saving transitions.** One day has 23 hours and another has 25 in affected time zones.
- **2038.** Systems that count seconds in a signed 32-bit integer run out of room on 19 January 2038.

## Checklist: dates to test in your code

| Case | What to verify |
|---|---|
| 29 February | "One year from today" and anniversary logic still work on a leap day |
| 31 December in a leap year | Day-of-year arithmetic handles day 366 |
| 1 January | Week number and week-year may belong to the previous calendar year |
| Clock change days | A local day can be 23 or 25 hours long; arithmetic on hours or "end of day" can drift |
| 19 January 2038 | No signed 32-bit Unix timestamp assumptions remain |

## Known failure patterns

- **Week-year vs calendar-year confusion in format patterns.** In Java, `yyyy` is the calendar year and `YYYY` is the week-based year. For most of the year they print the same value; around New Year they diverge. `YYYY-MM-dd` on 31 December 2026 can produce `2027-12-31`, a full year ahead. Use lowercase `yyyy` unless you specifically want the ISO week-year.
- **Fixed-width date fields.** Storing a date as a compact number (for example `2201010001` for 1 January 2022) overflows a signed 32-bit integer, whose maximum is 2147483647. This crashed the Exchange malware scanner on 1 January 2022 and stopped mail flow. Every date in 2021 had fitted, so the code worked until the year changed.
- **Day-of-year counters.** Code that assumes at most 365 days per year fails on 31 December of a leap year. This froze Microsoft Zune players on 31 December 2008, when the internal clock could not handle day 366.

## Best practices

- Use a date/time library that distinguishes calendar dates from instants in time, and week dates from calendar dates. Do not roll your own arithmetic on stored integers.
- Store timestamps in UTC and convert to local time only at the edges.
- When parsing or formatting, state which year definition you mean (calendar vs week-based) and pin the locale and time zone explicitly.
- Add the checklist dates above to your test suite if the system handles dates, billing periods, expirations or scheduling.

## See also

- [TESTING.md](../languages/dotnet/TESTING.md) — how to structure tests, including parameterized cases for the checklist dates
