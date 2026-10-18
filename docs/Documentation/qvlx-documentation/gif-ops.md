---
title: GIF Ops
excerpt: >-
  **Add text to animated GIFs, directly in your browser.**<br>GIF Ops is a
  browser-based animated GIF editing tool developed by QVLx Labs.  It allows
  users to upload an animated GIF, customize text overlays on individual frames,
  preview the animation, and export the edited result as a GIF.  Unlike a static
  image captioning tool, GIF Ops supports frame-specific text and styling. This
  makes it possible to change captions, positions, colors, and other typography
  settings throughout an animation.
deprecated: false
hidden: false
icon: fad fa-circle-play
metadata:
  robots: index
---
## Key Features

| Feature             | Description                                          |
| ------------------- | ---------------------------------------------------- |
| GIF Upload          | Load an animated GIF from your device                |
| Drag and Drop       | Drop a GIF directly into the editor                  |
| Frame Timeline      | Navigate individual animation frames                 |
| Text Overlays       | Add text to individual frames                        |
| Typography          | Select fonts, size, alignment, and color             |
| Text Borders        | Add outlines with adjustable thickness and color     |
| Opacity             | Control text and border opacity                      |
| Positioning         | Drag text in the preview or enter X/Y offsets        |
| Batch Editing       | Apply settings across all frames or a selected range |
| Animation Preview   | Play and pause the edited animation                  |
| GIF Export          | Render an edited animated GIF                        |
| JSON Settings       | Export and import frame styling settings             |
| Client-Side Editing | Edit and render GIFs through browser JavaScript      |

## How GIF Ops Works

GIF Ops uses a frame-based editing workflow.

1. Upload an animated GIF.
2. Decode its frames.
3. Select a frame from the timeline.
4. Add or customize text.
5. Position the text on the preview.
6. Apply settings to other frames if needed.
7. Preview the animation.
8. Render and download the resulting GIF.

## Three Main Workspace Areas

### Project

Contains file loading, frame-range tools, and export options.

### Preview

Displays the selected GIF frame, animation playback controls, and a frame timeline.

### Text & Style

Contains text, font, color, border, opacity, and positioning controls for the selected frame.

## Per-Frame Editing

Each decoded frame has its own text settings.

You can give one frame a caption and leave another without text.

You can also change the position or styling of a caption as the animation progresses.

For consistent captions, use the batch editing controls.

## Fonts

Available font selections include:

- Impact
- Anton
- Inter
- System UI
- Arial Black
- Georgia
- Courier New

Actual rendering may depend on browser font availability and whether web fonts have loaded.

## Export Formats

| Format | Purpose                            |
| ------ | ---------------------------------- |
| GIF    | Final edited animation             |
| JSON   | Reusable text and styling settings |

JSON export does not include the original GIF image data.

## Privacy and Local Processing

GIF Ops performs its GIF editing operations in the browser.

The supplied implementation does not contain an upload endpoint for submitting GIF files to a QVLx editing server.

The page does load Google Fonts, which is a separate external resource request.

## Browser Compatibility

GIF decoding requires the WebCodecs `ImageDecoder` API.

The application directs users toward current Chromium-based browsers, including Chrome and Edge, when this API is unavailable.

GIF export additionally depends on the included `gifshot.js` library.

## Documentation

Continue with:

1. Quickstart Guide
2. Uploading GIFs and Navigating Frames
3. Text and Typography
4. Positioning and Batch Editing
5. Playback and GIF Export
6. JSON Settings
7. Privacy, Limitations, and Troubleshooting
