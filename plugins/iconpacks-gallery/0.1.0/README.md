[Chinese](README.zh.md) | English

# IconPacks.Gallery

Browse and search more than 37,000 icons from ten IconPacks libraries, export any icon as SVG or Path data, and convert SVG files into a single merged Path data string.

## What you get

- Ten icon packs: Feather, Fluent, Font Awesome, Heroicons, Ionic, Lucide, Material, Material Community, Remix, and Tabler.
- Search by icon name, tag, or both; filter by pack and variant.
- Favorites, recently copied icons, page sizes of 120, 240, or 360, and color swatches for previewing.
- SVG export sets the viewBox attribute. Path export keeps the two leading canvas markers so the original spacing is preserved.
- A local SVG conversion workspace that unions shapes and strokes into one mono-color Path data result; original colors and layers are not preserved.

## Commands

| Type this | What happens |
| --- | --- |
| `icon`, `icons`, `gallery`, `iconpacks`, or `svg`, optionally followed by a query | Opens IconPacks.Gallery with the query prefilled, for example `icon arrow down`. |
| `convertShapetoPath`, `svg to path`, or `转换SVG` | Opens the SVG-to-Path converter. If an `.svg` file is attached to the launcher, it loads immediately. |

## Browse and export icons

1. Open IconPacks.Gallery with `icon` or another gallery trigger.
2. Search by **Name + tag**, **Name**, or **Tag**, and narrow the list by pack or variant.
3. Switch between **All**, **Favorites**, and **Recent**.
4. Choose a preview color swatch and an export format: SVG or Path.
5. Copy with the copy button, **Enter**, or a double-click. The selected export format is remembered for the next copy, and copying adds the icon to Recent.

Star an icon to add it to Favorites. Use **Page size** to show 120, 240, or 360 icons at a time.

### Keyboard shortcuts

- **Arrow keys**: move the selected icon.
- **PageUp / PageDown**: change pages.
- **Enter**: copy the selected icon in the current export format.
- **Esc**: close the panel.

## Convert an SVG to Path data

1. Attach an `.svg` file to the launcher and run `convertShapetoPath`, or open the converter first.
2. Load an SVG with **Choose SVG** (or **Ctrl+O**) or **Paste SVG** (or **Ctrl+V**). Pasting accepts an SVG file in the clipboard, raw SVG markup, or text containing the path to an existing `.svg` file.
3. Compare the original SVG on the left with the merged mono-color Path preview on the right.
4. Hover the Path data box and click copy, or press **Enter**.

The converter preserves the original viewBox with the same two canvas markers as the gallery. For example, `viewBox="10 20 100 80"` adds `M10 20zM110 100z` at the start of the Path. Without a viewBox, the converter returns the merged path unchanged.

Conversion runs locally and transforms shapes and strokes into outlines before computing a boolean union. Features unsupported by the converter, such as masks, filters, embedded images, or text, show an inline error while keeping the original preview visible. SVG conversion requires Windows x64.

Conversion outputs geometry only. Every visible fill and stroke is merged into one Path data string, so single-color and multi-color SVGs both become one mono-color path. Fill colors, gradients, patterns, and layer separation are not preserved; shapes that overlap or are nested are unioned in the same way regardless of their original colors. To keep a multi-color appearance, keep the original SVG or split the colors into separate layers yourself.

## Privacy and data

- The bundled icon packs and SVG converter work locally without network access.
- Favorites, recent exports, and the preferred export format are stored in the plugin's local storage.
- SVG markup pasted into the converter is written to a temporary file only while conversion and preview rendering need it, then removed.
- Original SVG files and the browser or system files are never modified.

## Notes

- Enter copies whichever export format is currently selected in IconPacks.Gallery.
- The converter creates Path data only; it does not save a replacement SVG file.
- No command has a default global hotkey; assign one in XTools if needed.
