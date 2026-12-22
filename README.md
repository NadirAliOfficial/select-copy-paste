# Select & Paste

A tiny Chrome extension: select text to copy it instantly, double-click any editable field to paste. No keyboard shortcuts to remember.

## Features

- **Select to copy** — release your mouse (or finish a keyboard selection) after selecting text and it's copied automatically
- **Double-click to paste** — double-click any input, textarea, or editable field to paste your clipboard at the cursor
- **Works with keyboard selection too** — Shift+Arrow, Ctrl+A, etc. all trigger auto-copy, not just mouse drags
- **Copy confirmation** — a small "Copied" flash confirms it worked
- **Password field safe** — never auto-copies out of a password input
- **One-click toggle** — pause it from the popup without disabling the extension
- **Clipboard history** — remembers your last 20 copies; click any of them in the popup to paste it into the field you were last typing in
- **Pinned snippets** — pin frequently-used text (email, canned replies, etc.) so it never falls out of history, up to 9 pins

## Installation

1. Go to `chrome://extensions` (or `brave://extensions`)
2. Enable **Developer mode**
3. Click **Load unpacked** → select this folder

## Note

Double-click normally selects the word under your cursor. This extension overrides that behavior on editable fields (inputs, textareas, contenteditable) to paste instead. Double-click still works normally everywhere else, like selecting a word on a webpage.

## Description

This Chrome extension automatically copies any text the user selects—whether by mouse drag or keyboard selection—and stores it in a short‑term history (up to 20 entries). When the user double‑clicks an editable field, the extension pastes the most recent copied text (or a pinned snippet) at the cursor position. A popup UI lets the user view, pin, and re‑use recent copies.

## Project Structure

- `manifest.json` – Chrome extension manifest defining permissions and scripts.
- `content.js` – Content script injected into web pages; handles selection detection, copying, and double‑click paste.
- `popup.html` – HTML for the extension popup UI.
- `popup.js` – Logic for the popup UI: displaying history, pins, and toggling the extension.
- `README.md` – This documentation file.
- `LICENSE` – MIT license.

## Usage

After loading the unpacked extension, it works automatically:
- Select any text on a page → it is copied instantly.
- Double‑click inside an input, textarea, or content‑editable element → the last copied text is pasted.
- Click the extension icon to open the popup, view history, pin items, or disable the extension.

## License

MIT
