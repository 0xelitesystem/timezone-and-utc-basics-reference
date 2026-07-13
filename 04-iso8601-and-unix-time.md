# ISO 8601 and Unix time

ISO 8601 and Unix time are two unambiguous ways to write down an instant. ISO 8601 is a human-readable text format that spells out the date and time and includes an explicit offset or a Z for UTC, for example 2026-07-13T14:30:00Z. Unix time is a single integer counting seconds since a fixed starting point, for example 1784471400. Both remove ambiguity; use ISO 8601 for text interchange and Unix time for compact internal storage or math.

## ISO 8601

ISO 8601 writes a timestamp as year-month-day, the letter T, then hours:minutes:seconds, followed by a time zone indicator. The trailing Z means UTC (often read as Zulu), while an explicit offset like +05:30 or -05:00 states the local gap. Compare these three, which all denote the same instant:

```
2026-07-13T14:30:00Z          (UTC)
2026-07-13T09:30:00-05:00     (offset -05:00, same instant)
2026-07-13T20:00:00+05:30     (offset +05:30, same instant)
```

The critical habit is to always include the Z or the offset. A string like `2026-07-13T14:30:00` with no zone indicator is ambiguous, because nothing says which region's clock it refers to. ISO 8601 is the right default format for APIs, logs, and any timestamp stored or sent as text, precisely because it can carry the zone information explicitly.

## Unix time

Unix time (also called epoch time) is the number of seconds that have elapsed since 1970-01-01T00:00:00Z, the Unix epoch. It is a single integer, always in UTC, with no formatting to misread and no zone to omit. For instance, 1784471400 corresponds to 2026-07-13T14:30:00Z. Because it is a plain number, it is compact to store, trivial to compare (larger means later), and easy to do arithmetic with (subtract two values to get a duration in seconds). Some systems use milliseconds instead of seconds, so confirm the unit before mixing values.

## When to use which

Use ISO 8601 when the timestamp will be read by a human or exchanged between systems as text, because it is self-describing and legible. Use Unix time when you want a compact, unambiguous internal representation that is cheap to sort and to subtract. Both are inherently UTC-anchored, which is exactly why they are safe: neither depends on a local clock to interpret. Whichever you pick, never store a bare local time string without a zone indicator, since that reintroduces the ambiguity these formats exist to remove.
