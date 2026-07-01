# Pitch Unit

A single-file, browser-only pitch shifter. Drop in an audio file, drag the slider, get a cartoon-pitched (or pitched-down) version back as a WAV — no upload, no install, no backend.

This is **pitch shifting**, not voice cloning. It changes pitch while keeping tempo constant; it does not transform timbre into any specific voice or character.

## Use it

- **Online:** open `index.html` via GitHub Pages (Settings → Pages → deploy from `main`), or
- **Locally:** download `index.html` and open it in any modern browser.

No build step. No dependencies to install — Tone.js loads from a CDN.

## How it works

- Audio decoding: native Web Audio API (`decodeAudioData`)
- Pitch shifting: [Tone.js](https://tonejs.github.io/) `PitchShift` node (granular, tempo-independent)
- Export: manual WAV encoder (16-bit PCM), rendered offline via `Tone.Offline`
- Waveform preview: drawn from the actual decoded audio, bar spacing scales with the pitch slider

## Limitations

- Pitch shifting quality depends on Tone.js's granular algorithm — extreme settings (>+18 semitones) introduce audible artifacts
- WAV export only (no MP3 encoding)
- Large files (long songs) take longer to render on export since it's processed offline in the browser

## License

MIT — see [LICENSE](./LICENSE).
