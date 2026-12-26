[Chinese](README.zh.md) | English

# Color Picker

Pick a color from anywhere on the screen, copy it in your preferred format, and convert between HEX, RGB, and HSL in a local palette.

## What you get

- A full-screen eyedropper that freezes the screen and magnifies the pixel under the pointer.
- HEX, RGB, and HSL values with independent copy actions.
- A default copy format used when you confirm a screen pick.
- Up to 20 recent colors that you can reuse with one click.

## Commands

| Type this | What happens |
| --- | --- |
| `pick`, `color picker`, `eyedropper`, `screen color`, or `hex` | Starts screen color picking. |
| `palette`, `color`, `convert`, or `rgb` | Opens the color converter. |
| `palette rgb(0, 153, 255)` or `color #09f` | Opens the converter with that color loaded. |
| `#0099FF`, `rgb(0, 153, 255)`, or `hsl(210, 100%, 50%)` | Opens the converter directly. |

## Pick a color from the screen

1. Run `pick`.
2. Move the pointer over the pixel you want. Use the arrow keys to move the sample one pixel at a time if you need precise positioning.
3. Press the left mouse button or **Enter** to confirm.
4. The color is copied in the default copy format selected in the color converter, which is HEX until you change it, and is added to recent colors.

Press the right mouse button or **Esc** to cancel without copying. Only one screen-picking session can run at a time.

## Convert and copy colors

The color converter accepts:

- `#RGB` and `#RRGGBB`
- `rgb(r, g, b)` with values from 0 to 255
- `hsl(h, s%, l%)` with hue from 0 to 360 and saturation/lightness from 0% to 100%

The panel shows the current color as HEX, RGB, and HSL. Copy any row independently, or click the main swatch to copy the selected default format. Click a recent swatch to load that color again. Clearing recent history requires a second confirmation.

If the input is invalid, the original text stays in place, copying is disabled, and the panel explains what needs to be corrected.

## Privacy and data

- Screen capture, conversion, and clipboard writes happen locally.
- The default copy format and recent colors are stored in the plugin's local storage.
- The plugin does not save screenshots, read other clipboard contents, or use the network.

## Notes

- Picking is limited to pixels visible on the current desktop when the session starts.
- A display layout change, capture failure, plugin disable, or unload ends the active picking session safely.
- No command has a default global hotkey; assign one in XTools if needed.
