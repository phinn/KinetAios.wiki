> 🌐 Language: **English** | [中文](Multimodal.zh-CN.md)

# Multimodal (Image / Voice / Screenshot)

KinetAios supports multimodal input: **image attachment**, **voice input**, and **regional screenshot**. These let you send visual context to the AI without typing.

## Image input

- **Attach**: click the 📎 button in the composer toolbar to select image files (multi-select supported).
- **Paste**: `Ctrl/Cmd+V` to paste clipboard images directly.
- **Drag-drop**: drag image files into the composer area.
- Images are sent as base64 to the model (if the model supports vision).
- Base64 image blocks are hidden from the user's message bubble (to avoid cluttering the chat).

## Voice input

- **Toggle**: ⚙ → Behavior → Voice Input (default: off).
- **How it works**: uses VAD (Voice Activity Detection) — not Web Speech API. The `MediaRecorder` captures audio, then an API transcribes it to text.
- **Auto-send**: when enabled (`voiceAutoSend`), transcribed text is sent automatically after you stop speaking.
- Click the 🎤 button in the composer toolbar to start/stop recording.

### Troubleshooting

- **Mic permission denied**: the first time you click 🎤, the OS will prompt for microphone access. Grant it.
- **No transcription**: check your internet connection (transcription is API-based, not local).
- **Web Speech API issues**: we switched away from Web Speech API to VAD because of browser compatibility issues.

## Regional screenshot

- **Capture**: click the 📷 button in the composer toolbar (if visible — may be hidden in some versions due to bugs; see [[Issues-Summary]]).
- **Drag-select**: drag to draw a selection rectangle on screen. The selected region is captured as a base64 image.
- **Overlay**: a semi-transparent overlay covers the screen during selection. `mousemove`/`mouseup` are bound to `document` to prevent event leakage.
- After capture, focus returns to the composer automatically.

### How it works

1. `desktopCapturer.getSources()` grabs the screen.
2. A full-screen overlay (`div`) is shown on top of all windows.
3. User drags to select a region.
4. The region is cropped from the full screenshot.
5. Base64 image is inserted into the composer as an attachment.

### CSP note

CSP must allow `data:` and `blob:` in `img-src` for base64 screenshots to display. This is configured in `index.html`'s Content-Security-Policy meta tag.

## Visual Inspector

Related to but distinct from screenshot: **Visual Inspector** lets you click on elements in the preview panel and send them to the AI for code modification.

- **Activate**: open the preview tab, click the inspect button.
- **Click elements**: click any element in the preview to select it.
- **Send to AI**: the selected element's HTML + context is sent as a prompt.
- **ESC**: cancel inspection mode.

See [[Files-and-Preview]] for more on the preview panel.

## Source files

| File | Purpose |
|---|---|
| `src/renderer/app.ts` | Composer toolbar buttons, image/voice/screenshot handlers |
| `src/main/main.ts` | `desktopCapturer`, IPC handlers for screenshot |
| `src/renderer/styles.css` | Overlay, attach-row, composer styles |
