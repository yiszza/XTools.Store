[Chinese](README.zh.md) | English

# Web Quick Open & Bookmarks

Open favorite websites with short aliases, search your own shortcuts together with Chrome and Edge bookmarks, and keep everything on your computer.

## What you get

- Open saved sites directly from the launcher with a short alias.
- Search custom shortcuts and imported Chrome or Edge bookmarks from one place.
- Pin frequently used shortcuts, see recently used items, and organize them in a visual manager.
- Import separate read-only snapshots for different browsers or browser profiles without changing the browser's own bookmark files.

## Commands

| Type this | What happens |
| --- | --- |
| `go <alias>` | Opens the exact custom shortcut with that alias. |
| `bm <words>`, `bookmark <words>`, `find <words>`, or `书签 <words>` | Searches shortcut titles, aliases, website addresses, hosts, and bookmark folders. |
| `bm`, `bookmark`, `find`, or `书签` | Lists pinned and recently used websites. |
| `manage`, `websites`, `shortcuts`, or `bmgr` | Opens the website manager. |
| `manage <url>` or `收藏网址 <url>` | Opens the add form with the website address already filled in. |

You can also type a complete HTTP or HTTPS address directly to open the add form.

## Examples

- `go gh` opens the shortcut whose alias is `gh`.
- `bm docs` searches all websites for `docs`.
- `bookmark` shows pinned and recently used entries.
- `manage https://example.org/docs` prepares a new shortcut for that address.

## Website manager

### Add and organize shortcuts

1. Open **Manage Websites** with `manage` or another manager trigger.
2. Add a title, alias, and HTTP/HTTPS address for a custom shortcut.
3. Edit, pin, copy the address, open, or delete the shortcut from its row.

Aliases are 1–32 letters, digits, underscores, or hyphens. Deleting a custom shortcut requires confirmation.

### Import Chrome or Edge bookmarks

1. In the website manager, choose **Add source** / **Choose browser bookmarks file**.
2. Select the Chromium-format `Bookmarks` file for the browser profile you want:
   - Chrome: `%LOCALAPPDATA%\Google\Chrome\User Data\<profile>\Bookmarks`
   - Edge: `%LOCALAPPDATA%\Microsoft\Edge\User Data\<profile>\Bookmarks`
3. Review the preview, then confirm the import.

Imported items are read-only. Use **Save as shortcut** on an imported bookmark to create an editable custom copy; the imported bookmark stays unchanged. You can manually **Refresh** a source to reread its file, or **Remove** the source and its snapshot from this plugin. Removing a source never modifies the browser's bookmark file. An empty snapshot needs a second confirmation before it replaces an existing snapshot.

## Privacy and data

- All shortcuts and imported snapshots are stored locally in this plugin's data directory.
- Browser bookmark files are only read during an import or manual refresh; they are never modified.
- The plugin does not read browsing history, download favicons, or use the network.
- If the local data file is corrupt, unsupported, or not writable, the plugin preserves it and refuses unsafe writes instead of replacing your data.

## Notes and limits

- Imports support the Chromium `Bookmarks` file used by Chrome and Edge, not exported HTML bookmark pages or Firefox backups.
- Imported snapshots are read-only. Copy an item to your custom shortcuts if you want to edit or pin it.
- No command has a default global hotkey; assign one in XTools if needed.
