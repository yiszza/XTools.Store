[Chinese](README.zh.md) | English

# JSON Editor

Paste JSON into the launcher to validate it, format or minify it, browse it as a tree, and copy the result. All processing stays in memory on your computer.

## What you get

- Strict JSON validation with line and column error details.
- Two-space formatting and compact minification.
- Text view and a lazily loaded tree view.
- Direct copy of valid results, with stale or invalid results disabled.

## Commands

| Type this | What happens |
| --- | --- |
| `json {"name":"demo"}` | Opens the editor with the JSON loaded. |
| `format json [1,2,3]` | Opens the editor with the array loaded. |
| `minify json {"a":1}` | Opens the editor with the object loaded. |
| `{ "a": 1 }` or `[1, 2, 3]` | Opens the editor directly from a raw JSON value. |

Any trigger followed by JSON opens the editor; `json`, `json editor`, `format json`, `minify json`, and `formatter` are available as command triggers. You can also open an empty editor and paste JSON into it.

## Editing and shortcuts

- The editor validates continuously using strict JSON rules: one root value, no comments, no trailing commas, and a maximum nesting depth of 128.
- **Ctrl+Enter** formats immediately with two-space indentation.
- **Ctrl+Shift+Enter** minifies immediately.
- **Ctrl+Z** uses the editor's native undo.
- Switch between **Text** and **Tree** views. Large containers load children in pages.
- A syntax error shows its line and column; select the error to move the cursor to the offending character.

## Limits

- Input is limited to 2 MiB of UTF-8 JSON.
- Above 256 KiB, automatic preview pauses and the tree view is disabled. Use **Ctrl+Enter** or **Ctrl+Shift+Enter** to format or minify manually.
- Formatted output is limited to 8 MiB.
- Invalid input disables copying and prevents a previous valid result from being used.

## Privacy and data

- JSON is processed locally in memory only.
- The plugin does not read the clipboard, write files, save recent input, or use the network.

## Notes

- JSON with comments or trailing commas is rejected because the editor validates strict JSON.
- No command has a default global hotkey; assign one in XTools if needed.
