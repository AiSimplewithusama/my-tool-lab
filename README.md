# my-tool-lab

**Privacy-first browser tools suite — 100% client-side. Zero AI. Zero network. Zero accounts.**

A modular collection of small, deterministic utilities that live in your browser. Inspired by the idea of Microsoft PowerToys, but built for people who want tools that work offline, never phone home, and contain no machine learning, no models, and no external inference.

## Principles

- **Offline by default.** Every tool works with no internet after the page loads.
- **No AI / ML.** No models, no embeddings, no OCR, no generative features, no “smart” suggestions. Only explicit, understandable operations.
- **Client-side only.** All processing happens in your browser. Nothing is uploaded or sent anywhere.
- **Modular.** Each tool does one job. Easy to add more without breaking the rest.
- **Open formats.** Inputs and outputs are plain text, JSON, CSV, or simple files you control.
- **Minimal permissions.** No install, no accounts, no plugins in the first version.

## What’s included right now

Open `index.html` in any browser (or serve the folder). Tools currently available:

- Text Diff
- JSON Formatter / Minify / Validate
- Timestamp & Timezone converter
- Color preview
- Hash generator (SHA-256/384/512)
- Base64 encode / decode
- UUID v4 generator
- Password generator (crypto-secure)
- Aspect ratio calculator
- Text counter (characters, words, lines)
- Case converter
- Unit converter (length, weight, temperature — expandable)
- **Regex Tester** (pattern, flags, matches + groups)

## How to use

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Click the tool buttons at the top. Everything stays on your machine.
4. Optional: enable GitHub Pages on this repo for a live version, or just keep the file locally.

A plain-language guide is in `USE-ME.md`.

## Roadmap (next tools to consider)

- CSV viewer / simple filter
- Markdown preview
- Image format conversion / resize (client-side, no upload)
- Simple checklist / local notes (stored in localStorage)
- File size & bitrate calculators
- More unit conversions
- Contact sheet generator for images (client-side)

All additions must stay offline, client-side, and free of AI/ML.

## License

MIT — use, fork, and adapt freely. No AI dependencies ever.

---

Built as a practical, shippable alternative to cloud tool sites. Start with the toolbelt, keep your data local.
