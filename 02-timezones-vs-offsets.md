# Time zones vs offsets

A time zone is not the same as an offset: an offset is a single fixed difference from UTC at one moment, while a time zone is a named region with a set of rules that determine which offset applies at any given date. A zone like America/New_York switches between -05:00 in winter and -04:00 in summer. So a zone can produce different offsets across the year, and treating the two as interchangeable is a common and costly mistake.

## An offset is a number

An offset is just a value: +02:00, -08:00, +05:30. It tells you the gap from UTC right now, but it carries no information about the future or the past. If you record only that an event happened at offset -05:00, you cannot correctly compute the local time of a future event in that place, because you do not know whether daylight saving will move the offset to -04:00 by then. An offset is a snapshot, accurate for one instant and nothing more.

## A time zone is a rulebook

A time zone is a named geographic region plus the complete history and future schedule of its offset changes. America/New_York encodes that the region uses -05:00 in standard time and -04:00 during daylight saving, and exactly when those transitions happen each year. Europe/London, Asia/Kolkata, and Australia/Adelaide each carry their own rules, including places that shifted their rules over the decades. The authoritative source for these rules is the IANA time zone database, which software uses so it does not have to hardcode a schedule that governments periodically change.

## Why the distinction matters

Store a zone name, not just an offset, whenever you need to reason about local time in the future. If a user schedules a recurring 9:00 AM meeting in America/Chicago, you must store the zone, because the correct UTC instant for 9:00 AM local shifts by an hour when daylight saving begins and ends. Had you stored only the offset that applied when they created it, the meeting would drift by an hour half the year. Offset answers what is the gap right now; zone answers what will the gap be on any date, and only the zone survives daylight saving.
