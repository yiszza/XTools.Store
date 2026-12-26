[Chinese](README.zh.md) | English

# Screenshot Tools

Capture screenshots, annotate them, recognize text locally with PP-OCRv6, and translate text or recognized image text from one integrated command set.

## What you get

- Region, fullscreen, and scrolling screenshots with an annotation editor.
- Local PP-OCRv6 text recognition in three quality tiers.
- Text translation plus image-to-translation and capture-to-translation workflows.
- A settings page for the save folder, OCR model, default target language, and translation providers.

## Commands

| Type this | What happens |
| --- | --- |
| `capture`, `screenshot`, `screen capture`, `region capture`, or `snip` | Starts region capture and opens the annotation editor. Default hotkey: `Ctrl+Alt+A`. |
| `quickshot`, `snapshot`, `quick shot`, `fullscreen screenshot`, or `instant screenshot` | Captures the full desktop and opens the annotation editor. |
| `longshot`, `scrollshot`, `scroll capture`, `long screenshot`, or `scrolling screenshot` | Starts a scrolling screenshot session. |
| `screenshots`, `recent screenshots`, `screenshot history`, or `recent` | Lists up to 10 recent saved screenshots and the screenshots folder. |
| `ocr`, `recognize text`, `text recognition`, `extract text`, or `image to text` | Recognizes text from a pasted image, image file, or clipboard image. |
| `capture ocr`, `shot ocr`, `screenshot ocr`, or `ocr screenshot` | Captures a region, recognizes its text locally, and opens the result window. |
| `translate`, `translation`, `translator`, `text translate`, or `image translate` | Translates text directly, or runs local OCR on an image and translates the recognized text. |
| `capture translate`, `shot translate`, `screenshot translate`, or `translate screenshot` | Captures a region, recognizes its text, translates it, and opens the translation result. |

The same actions are available through the Chinese triggers shown in XTools search, such as `截图`, `全屏截图`, `长截图`, `最近截图`, `文字识别`, `截图并识别`, `翻译`, and `截图并翻译`.

## Settings and hotkey

Open **Settings > Installed extensions > Screenshot Tools** to configure:

- **Screenshot save folder**: leave empty to use the default folder.
- **OCR model**: PP-OCRv6 Tiny (fast, default), Small (balanced), or Medium (accurate). Tiny comes with the plugin. Selecting a missing Small (about 25 MiB) or Medium (about 96 MiB) in settings, OCR or image translation prompts you to download it from NuGet. You can track progress or cancel.
- **Default target language**: used when opening a translation panel.
- **Translation providers**: enable or disable providers, pin one to the top, or change their order. The first enabled provider is the default; you can switch providers manually when a translation fails.

Changes save automatically. The default target language takes effect the next time you open a translation panel. If all translation providers are disabled, screenshots and OCR still work.

`Ctrl+Alt+A` starts region capture by default. If Windows cannot register that hotkey, the commands still work from XTools search.

## Capture and annotate

- Region and fullscreen capture open the annotation editor. Use rectangle, ellipse, arrow, pen, text, and mosaic tools with the available colors and thickness controls.
- Undo individual edits, clear annotations, then save as PNG or confirm to copy the image to the clipboard.
- Cancelling the save dialog keeps the editor open so no edits are lost.
- Scrolling screenshot: select the area, scroll the page slowly, and let the indicator stitch new rows. If stitching pauses, scroll back until the overlapping content matches and it continues. Click **Done** to finish; maximum height is enforced.
- **Recent Screenshots** lists the newest files from the configured save folder and includes an action to open the folder itself.

## Recognize and translate text

- OCR runs locally with PP-OCRv6. It works with image files, pasted images, and the current clipboard image.
- The OCR panel and capture result window show editable text with copy and paste actions.
- `translate` accepts typed text directly. For an image or image file, it runs local OCR first and then translates the recognized text.
- The built-in translation pool includes 20 keyless providers and 20 languages, plus automatic source/target detection and selection.
- Only enabled providers are used. After a failed request, retry or switch to another enabled provider; text is not silently forwarded to the rest of the providers.

## Privacy and data

- Screenshots and OCR processing stay on this computer. Model downloads send no images. Verified models are cached in the plugin data folder for offline use. If an upgrade leaves your preferred model unavailable, the plugin temporarily uses Tiny. Select your preferred model again to download it.
- Only text you send for translation is transmitted to the selected translation provider.
- The plugin has no cloud sync and does not monitor the screen in the background.
- Recent screenshots are read from the save folder you configure.

## Notes and limits

- Translation requires at least one enabled provider and network access to that provider.
- OCR quality depends on image clarity and the selected model; try a clearer image or a higher model tier if text is missed.
- Long screenshots need overlapping content while scrolling; keep the scroll amount small for reliable stitching.
- No screenshot capture happens unless you run a command or press the configured hotkey.
