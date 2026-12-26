[Chinese](README.zh.md) | English

# Timestamp Tools

Convert between Unix timestamps and readable local date-time values, or get the current timestamp in seconds and milliseconds.

## What you get

- 10-digit Unix seconds and 13-digit Unix milliseconds conversion.
- Recognizes common local date-time inputs and shows local time, UTC time, seconds, and milliseconds together.
- A current-timestamp command with both seconds and milliseconds results.
- One-click copy of any conversion result.

## Commands

| Type this | What happens |
| --- | --- |
| `timestamp 1700000000` | Converts Unix seconds to local time, UTC time, Unix seconds, and Unix milliseconds. |
| `timestamp 1700000000000` | Converts Unix milliseconds to the same four results. |
| `timestamp 2027-06-01 09:30:00` | Converts a local date-time to Unix seconds and milliseconds. |
| `now`, `current timestamp`, or `unix now` | Shows the current Unix timestamp in seconds and milliseconds. |
| `时间戳 1700000000` or `时间戳 2027-06-01 09:30:00` | Same conversion using a Chinese trigger. |
| `当前时间戳` or `当前时间` | Shows the current Unix timestamp in seconds and milliseconds. |

A bare 10- or 13-digit numeric timestamp, or a date-time with a numeric year and `-` or `/` separators, can be recognized as a direct query. Select any result to copy its value.

## Examples

- `timestamp 1700000000` shows local and UTC date-time values plus the matching second and millisecond timestamps.
- `timestamp 2027-06-01 09:30:00` turns a local date-time into Unix seconds and milliseconds.
- `now` copies whichever current timestamp format you select.
- `当前时间戳` shows the current seconds and milliseconds in the Chinese interface.

## How conversion works

- A 10-digit value is treated as Unix seconds; a 13-digit value is treated as Unix milliseconds.
- Date-time strings without an explicit time zone are interpreted in your local time zone.
- Conversion results are displayed in `yyyy-MM-dd HH:mm:ss` format, with the local UTC offset shown in the local-time subtitle.
- Invalid, empty, or out-of-range input shows a hint instead of a result.

## Privacy and data

- All parsing and conversion happen locally using your computer's clock and time zone.
- The plugin has no settings, stores no data, and does not use the network.

## Notes and limits

- Unix timestamps are interpreted as UTC instants; only the local and UTC display strings vary by time zone.
- Recognized date-time formats follow the current and invariant .NET date-time parsers; explicit numeric formats are the most predictable.
- No command has a default global hotkey; assign one in XTools if needed.
