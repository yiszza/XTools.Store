[Chinese](README.zh.md) | English

# PowerDisplay Brightness

Adjust external monitor brightness from XTools through DDC/CI, either with a full slider panel or with quick percentage commands.

## What you get

- A brightness card for every controllable external display.
- Quick commands to set any display or all displays to 0–100%.
- One-step brighten and dim actions for every controllable display.
- Optional linked adjustment for multiple displays, and optional brightness restoration after wake or display changes.

## Commands

| Type this | What happens |
| --- | --- |
| `brightness` or `亮度` | Lists the current brightness of each controllable display. |
| `brightness 70`, `set brightness 70%`, or `把亮度调到 60%` | Lists results for setting all displays or one display. Select a result to apply it. |
| `brightness control`, `display`, `monitor`, or `eye care` | Opens the Display Brightness panel. |
| `屏幕亮度`, `调亮度`, `显示器亮度`, or `调节亮度` | Opens the Display Brightness panel. |
| `brighten`, `brighter`, `brightness up`, or `brightness+` | Raises every controllable display by one step (10%). |
| `dim`, `dimmer`, `brightness down`, or `decrease brightness` | Lowers every controllable display by one step (10%). |

The quick percentage results only change brightness after you select one. The brighten and dim actions apply immediately.

## Display Brightness panel

- Each controllable display has its own card with a slider and current percentage. Brightness is written when you release the slider.
- Turn on **Link displays** so moving one slider adjusts every display together.
- **Restore after wake** remembers the last working brightness for each monitor and restores it after wake or display changes.
- Displays are detected in the background and refreshed when monitors are connected or disconnected.
- Use **Refresh** to scan again if a monitor was just connected.

## Examples

- `brightness 50` shows options to set all displays or one display to 50%.
- `brightness` shows the current percentage of each display.
- `brighten` raises every controllable display by 10%.
- `dim` lowers every controllable display by 10%.
- `屏幕亮度` opens the slider panel.

## Privacy and data

- Display detection and brightness control run locally through Windows monitor APIs and DDC/CI.
- Link mode, wake restoration, step size, and the last working brightness per monitor are stored in the plugin's local storage.
- The plugin does not use the network.

## Troubleshooting and limits

- DDC/CI usually works with external monitors connected over HDMI, DisplayPort, or USB-C. Built-in laptop panels generally do not support it.
- Enable DDC/CI in the monitor's on-screen menu if the monitor does not appear or does not respond.
- Some monitors take 0.1–0.5 seconds to acknowledge a brightness write.
- A monitor may advertise incomplete DDC/CI capabilities; the plugin still tries both common brightness control paths.
- If no monitor is found, check the OSD setting and cable, then click **Refresh**.
- No command has a default global hotkey; assign one in XTools if needed.
