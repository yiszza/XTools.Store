[Chinese](README.zh.md) | English

# File Search

Find files by name through a local NTFS index instead of scanning the disk each time you type. Results open directly from the launcher, and searches do not require administrator rights.

## What you get

- Fast filename search over a local full-disk index.
- Up to 24 filename matches per query, with path and size details.
- A status panel showing service readiness, item count, revision, protocol version and pinyin table status.
- While enabled in XTools, the plugin starts the installed PulseIndex service when possible and stays connected even with the search window closed. Disabling the plugin or exiting XTools releases the connection.

## Commands

| Type this | What happens |
| --- | --- |
| A filename directly, such as `readme` | Searches the local index for that filename. |
| `search readme`, `find readme`, `file readme`, `files readme`, or `filename readme` | Removes the command word and searches for `readme`. |
| `文件 readme`, `找文件 readme`, `搜索文件 readme`, or `全盘搜索 readme` | Same filename search with Chinese triggers. |
| `index`, `status`, `index status`, `file index`, or `build index` | Opens the File Index status panel. |
| `索引状态`, `文件索引`, or `索引` | Opens the File Index status panel. |

Select a result and press **Enter** to open the file or folder at that path.

## First-time setup

1. Open the status panel with `index status`.
2. If the page says no index service is available, install and enable the Pulse index service, or click **Build index** / **建立索引**.
3. Clicking **Build index** asks for administrator approval once and starts the index service. The first build can take tens of seconds; later searches use the completed index.
4. Return to the launcher and type a filename to search.

## Check index status

Enter `index status` to open the panel. The window adjusts its height when the service responds. Scroll the details area to read longer messages. Select **Refresh** in the upper right to check again.

When `C:\ProgramData\Pulse\Index` exists, select the folder icon in the upper right to open it.

## Examples

- `readme` searches directly for files whose names match `readme`.
- `全盘搜索 setup.exe` searches for `setup.exe`.
- `索引状态` opens the index status panel.
- Select a match and press Enter to open its location.

## Privacy and data

- The plugin queries the local index service; it does not scan the disk from the launcher.
- Building the index only reads NTFS change records and never modifies indexed files.
- Searches and index data stay on this computer. The plugin does not upload files or results.
- Search results are unavailable while the index service is offline.

## Notes and limits

- A query waits up to 800 ms for the index service; if it is busy or offline, no results are shown.
- Queries longer than 256 characters are shortened to the first 256 characters.
- The status panel can start a bundled or installed index service, but the executable must exist for the **Build index** action to work.
- No command has a default global hotkey; assign one in XTools if needed.
