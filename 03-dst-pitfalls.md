# DST pitfalls

Daylight saving time (DST) is the practice of shifting a region's clocks forward in spring and back in autumn, and it is the source of many time bugs because it makes local time non-linear. On the spring-forward day an hour is skipped, so some local times never occur; on the fall-back day an hour repeats, so some local times occur twice. Naive code that assumes local time always moves smoothly and uniquely breaks on exactly these two days.

## The spring-forward gap

When clocks spring forward, the local clock jumps, for example, from 01:59 straight to 03:00. The hour from 02:00 to 02:59 local time simply does not exist that day. If a user tries to schedule something for 02:30 local, that instant is undefined, and code must decide how to handle it (usually by shifting to 03:30 or rejecting it). Any calculation that adds 24 hours to a local time and expects the same wall-clock reading the next day will also be off by an hour across this transition. The day is 23 hours long in local terms.

## The fall-back overlap

When clocks fall back, the local clock repeats, for example, going from 01:59 back to 01:00, so the hour from 01:00 to 01:59 happens twice. A local time like 01:30 is ambiguous: it maps to two different UTC instants, one before and one after the transition. Logs, timestamps, and scheduled jobs recorded in local time during this window cannot be ordered reliably, because you cannot tell which 01:30 is meant. The day is 25 hours long in local terms. This is a direct reason to store UTC, which has no such overlap.

## How to avoid the traps

Avoid DST bugs by never doing arithmetic on local time and never storing local time as your source of truth. Do all storage and computation in UTC, where every day is a clean 24 hours with no gaps or overlaps, and convert to local only for display using a proper time zone library backed by the IANA database. When you must schedule future local events, store the zone name and let the library resolve the correct UTC instant at each occurrence, so spring-forward and fall-back are handled by rules rather than by your own guesswork. Treat local time as a presentation detail, not data.
