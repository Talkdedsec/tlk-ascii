# Changelog

## 1.3.1

- Updated Electron to 44.10.0 and the undici and fast-uri dependencies for security fixes; the build tooling now uses tar 7.5.24.

## 1.3.0

- FIGlet banners: 56 classic ASCII lettering fonts (ANSI Shadow, Slant, Bloody, DOS Rebel…) with a font gallery that previews your text. Copy text and TXT export give the banner exactly; PNG, GIF and video add colour gradients, glow and every screen effect.
- The last settings and demo come back after a reload.
- Installable web app with offline support (Install app in Chrome or Edge, Add to Home Screen on phones).
- The desktop app says when a newer release is out.
- New demo: FIGlet banner.

## 1.2.0

- New three-part workspace: a looks gallery on the left, the artwork in the middle, settings on the right.
- Looks gallery with search, categories, favourites (★) and saved presets, every tile a live render of your picture; 8 new looks (26 in all).
- Command palette (Ctrl+K) for every action, look, demo, panel and language.
- View toolbar above the canvas (undo, redo, before / after, zoom, focus mode) and a source dock below it.
- Timeline with scrubbing for videos and animated GIFs.
- Drag sideways on any setting label to change its value (Shift for fine steps).
- Applying a look or preset shows a toast with Undo.
- Focus mode (H) hides everything but the artwork.
- A short tips card on the first visit.

## 1.1.2

- Fixed: pictures were cropped at the top and bottom on the default text grid since 1.1.0; framing now uses the output's real aspect ratio, and baked titles are no longer squashed.
- Fixed: opening your own image, video, webcam or text after a demo kept the demo's title, inversion, cut-off and framing.
- Fixed: Turkish accents and tall blackletter capitals were cut off in text sources; blackletter fonts fall back to Pirata One for missing letters.
- Fixed: webcam GIFs were a single repeated frame.
- Fixed: the last panel tab could be clipped.
- Rendering is 5–8× faster (glyphs are written straight into pixel memory), so sliders respond immediately.
- Look thumbnails use their own renderer and no longer slow down the main preview.

## 1.1.1

- Video recording is back to fixed-rate capture, so recorded clips play in every browser; empty recordings show an error instead of downloading.

## 1.1.0

- New darkroom interface: neutral graphite, tabbed panel, accent colour taken from the current palette.
- Looks gallery with live thumbnails of your own picture, plus random looks.
- Edge and halftone drawing modes; Floyd–Steinberg, Atkinson and Bayer dithering.
- Visual character set and palette pickers; palette editor with up to 8 colours.
- Film grain and CRT screen curve.
- Framing: aspect presets, zoom, move (Alt + drag), rotate, mirror.
- Before / after split view, undo and redo, editable slider values.
- Export dialog with animated GIF, trimmed PNG and settings links.
- Three new demos: line sketch, colour halftone, one-bit Atkinson.

## 1.0.0

- Image, animated GIF/WebP, video, webcam, text, fire and plasma sources.
- 38 character sets in 9 categories, inject your own characters, ink-measured glyph ordering.
- 24 palettes, single colour or source colours; glow, chromatic aberration, scanlines, vignette.
- Blackletter titles, crisp or built from glyphs; cycle, flicker and wave motion.
- PNG (1×–4×), SVG, HTML, TXT, clipboard and video export; JSON presets.
- English and Turkish interface; ten demos built from public domain artwork.
- Offline Windows app (portable and installer) built from the same code.
