# UTC and offsets

UTC, Coordinated Universal Time, is the global reference clock that all local times are defined relative to. An offset is how far a local time sits ahead of or behind UTC, written as a plus or minus number of hours and minutes, such as +00:00, -05:00, or +05:30. UTC never shifts for daylight saving and belongs to no single region, which is exactly what makes it the reliable anchor for storing and comparing times.

## What UTC is

UTC is a single, worldwide time standard, effectively the successor to Greenwich Mean Time as the reference point. It does not observe daylight saving, it is not tied to any country's political decisions, and it moves forward steadily and unambiguously. When it is 14:00 UTC, that is a single instant experienced everywhere at once, even though the clocks on people's walls read different local numbers. Because it has no regional adjustments, two UTC timestamps can always be compared and sorted directly, which is why servers, logs, and databases should speak UTC.

## What an offset is

An offset is the fixed difference between a local clock and UTC at a given moment. A location at -05:00 shows a clock five hours behind UTC, so 14:00 UTC is 09:00 there. A location at +05:30 is five and a half hours ahead, so the same instant is 19:30. The offset lets you translate between UTC and a local reading: local time equals UTC plus the offset. Offsets can include half-hour and even 45-minute components, which is why assuming offsets are whole hours is a mistake.

## Why UTC is the anchor

Because UTC is constant and offsets are simple arithmetic from it, UTC is the natural common denominator for all time handling. If every timestamp you store is in UTC, you never have to wonder which region's clock produced it or whether daylight saving was in effect. You convert to a local reading only when a human needs to see it, by applying the appropriate offset for that person's location and moment. Storing UTC keeps the underlying instant precise; the local presentation is a view computed on top of it.
