# Time Zones and UTC Basics

A plain-language reference on handling time correctly in software: the difference between UTC and local time, what offsets and time zones actually are, why daylight saving time breaks naive assumptions, and how to represent timestamps unambiguously. It covers UTC, offsets versus zones, DST pitfalls, the ISO 8601 format, Unix timestamps, and the one rule that prevents most bugs: store UTC, convert at display.

## The core idea

The core rule of time handling is: store and compute in UTC, and convert to local time only when showing it to a person. UTC (Coordinated Universal Time) is a single global reference clock with no daylight saving and no regional adjustments, which makes it unambiguous. A time zone is a region's set of rules for offsetting from UTC, and those rules change with daylight saving and by government decision. If you keep everything in UTC internally and convert at the display edge, timestamps stay comparable, sortable, and correct no matter where your users or servers are.

## What is inside

- [01-utc-and-offsets.md](01-utc-and-offsets.md) the global reference clock and what an offset is.
- [02-timezones-vs-offsets.md](02-timezones-vs-offsets.md) why a zone is not the same as a fixed offset.
- [03-dst-pitfalls.md](03-dst-pitfalls.md) the concrete ways daylight saving breaks naive code.
- [04-iso8601-and-unix-time.md](04-iso8601-and-unix-time.md) two unambiguous ways to write a timestamp.
- [05-practical-rules.md](05-practical-rules.md) store UTC, convert at display, and the surrounding habits.

## The stance

This reference treats time as a solved problem with a clear default: UTC everywhere internally, an explicit offset or zone whenever a timestamp is written down, and conversion to local time only at the moment of display. Most time bugs come from storing local time, assuming an offset is a zone, or forgetting daylight saving exists. The rule below removes that whole category.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright RBL Industries LLC 2026.
