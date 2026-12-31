<p align="center">
  <img src="./GlowShot.png" width="320" alt="GlowShot">
</p>

<h1 align="center">GlowShot 1.1</h1>
<p align="center">
  Portable screenshots and screen recording for Windows x64, in HDR and SDR.<br>
  <a href="https://github.com/jakka3/GlowShot/releases/download/v1.1/GlowShot-1.1.exe"><strong>Download GlowShot 1.1</strong></a> ·
  <a href="#patch-notes">Patch notes</a> ·
  <a href="https://github.com/jakka3/GlowShot/releases">All releases</a>
</p>


## Installation

1. Download [GlowShot-1.0.exe](https://github.com/jakka3/GlowShot/releases/download/v1.0/GlowShot-1.0.exe).
2. Move the executable to a folder where you want to keep it. GlowShot is **portable** and needs no installer.
3. Double-click **GlowShot-1.0.exe** to open the launcher.
4. To launch GlowShot automatically when you sign in, open **Settings → General** and turn on **Start with Windows**. GlowShot will start in the system tray.

Closing the launcher keeps your shortcuts active. Click the tray icon to reopen it, or choose **Exit GlowShot** in the launcher to quit.

## Capture shortcuts

| Action | Default shortcut |
| --- | --- |
| Select a region | `Ctrl + Shift + C` |
| Capture the full monitor | `Ctrl + Shift + F` |
| Capture a window | `Ctrl + Shift + W` |
| Start or finish a recording | `Ctrl + Shift + V` |

Change these in **Settings → Capture shortcuts**. In the launcher, right-click **Window** to set a delay or **Capture video** to switch between GIF and MP4.

Capture a region, window or monitor. Annotate a screenshot or trim a recording, then copy it straight into a chat or save it to a file.

| Ocean | Lava Lamp |
| :---: | :---: |
| ![Ocean launcher with rising bubbles and shafts of sunlight](media/ocean.gif) | ![Lava Lamp launcher with drifting red and orange shapes](media/lava-lamp.gif) |

## Patch notes

### 1.1

- **Redesigned launcher and Settings.** Compact controls leave more room for the background. Use the eye to hide the controls, the folder to open screenshots or the brush to jump to Themes.
- **20 themes.** New options include Koi Pond, Paper Lanterns and Azure Atoll. Still previews make it easier to browse. Choosing a theme sets the capture menu to light or dark. You can override it until you switch themes again.
- **Capture shortcuts.** Screenshot and video menus now show and accept `Ctrl+S` for Save as and `Ctrl+C` for Copy to Clipboard.
- **Fixes.** The capture menu closes when text recognition fails or you exit the editor. Header alignment and logo hover behavior are fixed.
- **Update notes.** See what changed on the first launch after an update, or reopen the notes beside the GitHub button in Settings.

## Get started

Download **GlowShot-1.1.exe**, move it to a folder you want to keep and run it. No installer is needed. To start in the tray at sign-in, enable **Settings → General → Start with Windows**.

| Launcher | Settings |
| :---: | :---: |
| ![Launcher showing recent captures and capture modes](media/launcher.png) | ![Settings showing the five categories and active theme](media/settings.png) |

Closing the launcher keeps shortcuts active. Click the tray icon to reopen it or choose **Exit GlowShot** to quit. Click the version below the logo to check update settings.

## Capture shortcuts

| Action | Default shortcut |
| --- | --- |
| Select a region | `Ctrl+Shift+C` |
| Capture a monitor | `Ctrl+Shift+F` |
| Capture a window | `Ctrl+Shift+W` |
| Start or finish a recording | `Ctrl+Shift+V` |

Change these in **Settings → Capture shortcuts**. Right-click **Window** to choose a delay or **Video** to select GIF or MP4. Leave **Auto** on to follow the primary display, or choose **SDR · PNG** or **HDR · JXR**.

In either capture menu, press `Ctrl+S` to choose a file, `S` to save directly, `Ctrl+C` to copy, `E` to edit or `Esc` to cancel.

## Edit screenshots

Choose **Edit image** after capture or open a thumbnail under **Last captures**. Crop the image, add text and arrows, number steps, or blur private details. Choose **Save as** or **Copy to Clipboard** to apply your edits.

![Screenshot editor showing the annotation toolbar above Azure Atoll](media/image-editor.png)

To copy text from a screenshot, enable **Windows OCR** under **Settings → Screenshot capture**, then choose **Capture text** after capture. Available languages depend on your Windows language packs.

## Edit recordings

Choose **Edit clip** and drag the timeline handles to trim either end. Crop the frame or lower the frame rate before saving or copying.

![Video editor showing a Koi Pond recording with a trimmed timeline](media/video-editor.png)

MP4 supports optional system audio. GIFs are silent. In **Settings → Video capture**, the Discord limiter adjusts export quality or resolution to target a file under 20 MB. If the clip is still too large, trim it and try again.

Windows N editions may need the Media Feature Pack for MP4 recording.
