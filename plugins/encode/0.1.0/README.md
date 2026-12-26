[Chinese](README.zh.md) | English

# Encoding Converter

Convert text locally between plain text and Base64, URL encoding, HEX, and Unicode escapes, with a clear panel for choosing mode, direction, and character set.

## What you get

- Base64, URL, HEX, and Unicode escape conversion in both directions.
- UTF-8, UTF-16LE, GBK, and GB18030 character sets for byte-oriented modes.
- Instant results after a short debounce, or immediate conversion with Ctrl+Enter.
- A swap action that exchanges input and output and reverses the direction when possible.

## Commands

Type a trigger followed by text, and the converter opens with the right mode and direction already selected:

| Example | Result |
| --- | --- |
| `encode hello` or `base64 hello` | Base64 encoding with the input prefilled. |
| `decode aGVsbG8=` | Base64 decoding with the input prefilled. |
| `hex hello` | HEX encoding with the input prefilled. |
| `urlencode hello world` | URL encoding with the input prefilled. |
| `urldecode hello%20world` | URL decoding with the input prefilled. |
| `unicode A` | Unicode escape encoding with the input prefilled. |

You can also open the converter through the command list and enter text in the panel. Recognizable short Base64, URL-encoded, HEX, or `\uXXXX` text opens in decode mode automatically.

## Conversion modes

| Mode | Encode | Decode |
| --- | --- | --- |
| Base64 | UTF-8 bytes to Base64 | Base64 back to text using the selected character set |
| URL | Percent-encode reserved characters | Decode one URL-encoding layer |
| HEX | Text bytes to space-separated uppercase hexadecimal | Hexadecimal bytes to text using the selected character set |
| Unicode | Encode characters as `\uXXXX` escapes | Decode escapes and surrogate pairs |

## Panel behavior and limits

- Changing the input, mode, direction, or character set invalidates the previous result immediately.
- Normal edits convert after a 150 ms pause. Press **Ctrl+Enter** to run immediately.
- Input is limited to 1 MiB of UTF-8 text. Inputs over 64 KiB require **Ctrl+Enter** instead of automatic conversion.
- Output is limited to 8 MiB.
- If a decoded result contains NUL (`0x00`), copying is disabled because the clipboard cannot safely carry the full result.
- The swap button exchanges the input and output and reverses the direction when the selected mode supports it.

## Privacy and data

- All conversion happens locally in memory.
- The plugin does not save input or output, read the clipboard on its own, or use the network.

## Notes

- URL mode encodes or decodes reserved characters rather than parsing full URLs.
- For non-UTF-8 byte modes, choose the intended character set before decoding.
- No command has a default global hotkey; assign one in XTools if needed.
