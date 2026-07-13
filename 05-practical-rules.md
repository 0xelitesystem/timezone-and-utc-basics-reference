# Practical rules

The one practical rule that prevents most time bugs is: store and compute in UTC, and convert to local time only at the moment of display. Everything a server records (created timestamps, log lines, event times) should be UTC. The user's local time is a view rendered on top of that UTC value, using their time zone, at the last possible step. Keep the instant precise internally and the presentation local, and the two never contaminate each other.

## Store UTC, convert at display

When your code captures the current time, capture it in UTC and save it that way. When you show a time to a user, take that UTC value and convert it to their time zone right before rendering. This keeps all stored timestamps directly comparable and sortable regardless of where the server runs or where users are, and it means moving a server between regions changes nothing about your data. The conversion to local is cheap, repeatable, and reversible; storing local time is none of those.

## Be explicit about zones

Never store or transmit a timestamp without saying what it is relative to. In text, use ISO 8601 with a trailing Z or an explicit offset. When scheduling future local events, store the IANA zone name (like America/New_York), not just the offset, so daylight saving is resolved correctly at each occurrence. Capture the user's time zone deliberately rather than guessing from the server, and use a maintained time zone library backed by the IANA database instead of hardcoding offset rules that governments periodically change.

## Guard the edges

Beyond the main rule, a few habits prevent the remaining surprises. Do not do arithmetic on local times, because DST gaps and overlaps make them non-linear; do the math in UTC and convert afterward. Keep the systems in your stack agreeing on UTC, from the database session zone to the application runtime. Confirm whether a Unix timestamp is in seconds or milliseconds before combining values. And test explicitly around the spring-forward and fall-back transitions, since those two days are where naive time code fails. Store UTC, declare the zone, convert late, and the whole category of time bugs mostly disappears.
