# Xgo Smart Glasses Software Starter — Professional Product Sheet

**Version:** 1.5.2 Professional · **Price:** US$49 one-off · **Format:** single-file HTML demo + guides, works offline in any modern browser.

## What it is

A professional, single-file starter that simulates a smart-glasses heads-up display (HUD) in the browser — in the style of Meta Ray-Ban / Meta glasses, but as an original template, **not** Meta software. Open `glasses.html` and it works: no install, no account, no internet connection needed.

## Who it is for

- **Developers** who want a clean starting point for a glasses HUD — clock, weather, directions, voice commands, timer, notes, music controls, settings and a demo tour, all in one readable file.
- **Makers and sellers** who want to show what a glasses app could feel like before building the real thing.
- **People who are blind or have low vision**, and the carers, support workers and teachers who help them — Blind Mode and Walk Scan speak answers out loud in large, high-contrast text, using made-up demo scenes only.
- **Buyers who want to try it first** — the demo tour cycles through every main screen in 18 seconds.

## Features (all working locally, offline)

| Feature | What it does in this demo |
|---|---|
| Heads-up display | Live clock (device time), demo weather (Coolum Beach), demo directions home (2.1 km). |
| Voice commands (30) | 13 on-screen buttons + 30 documented commands: photo, time, directions, reminders, weather, messages, translate, timer, notes, music play / pause / next / volume. All simulated, with canned replies. |
| Demo PIN unlock | A 4-digit demo PIN (`1234`, changeable in `config.example.json`) locks the HUD until entered. Demo lock only — no biometrics. See `BIOMETRIC_NOTE.md`. |
| Settings | Brightness 40–100%, text size small / medium / large, metric (°C / km) or imperial (°F / mi). |
| Quick demo tour | Cycles through time, weather, directions, translate, timer and music every 3 seconds, with a step label and stop button. |
| Blind Mode | Spoken, large-text mode: “What is around me?”, “Is anyone near me?”, “What is ahead of me?”, “Where is the door?”, time, and “I need help”. Browser voice read-aloud (if available), large-text fallback. See `BLIND_MODE.md`. |
| Walk Scan | A “Scan Ahead” button in Blind Mode that speaks demo scans — “Clear ahead”, “A chair is 2 steps ahead on your left”, “Steps down ahead, take care”. Made-up demo text only. See `WALK_SCAN.md`. |
| Emergency voice command | Saying or typing “help”, “emergency”, “I need help” or “call for help” triggers the same emergency screen — spoken out loud and shown in large text: call 000 now (Australia), Lifeline 13 11 14. It never makes a real call. See `EMERGENCY.md` and `VOICE_COMMANDS.md` (#37–40). |
| Notes & timer | Demo notes kept on the page only; a simulated 10-minute timer with countdown. |

## What is in the kit

- `glasses.html` — the full demo (single file, no external requests).
- `README.md` — setup, features and limits.
- `VOICE_COMMANDS.md` — 30 voice commands + Blind Mode / Walk Scan commands.
- `BLIND_MODE.md` — how Blind Mode works, and its limits.
- `WALK_SCAN.md` — how Walk Scan works, and its limits.
- `BIOMETRIC_NOTE.md` — why there is no biometric scanner.
- `PROFESSIONAL.md` — this sheet.
- `config.example.json` — example settings (demo PIN, demo home, demo weather, units). No real keys or personal data.

## What it is NOT — the honest limits

- **Not a real smart-glasses app.** It does not run on real Meta Ray-Ban / Meta glasses out of the box, and it is not affiliated with or endorsed by Meta.
- **No camera, microphone, GPS, or live location.** No photo is taken, nothing is recorded, nothing is sent anywhere.
- **No face recognition.** Blind Mode and Walk Scan never recognise, name, or identify any person — no facial-recognition templates, no identification of anyone.
- **No biometric scanner.** No fingerprint, face, iris, voice-print or palm scanner; no biometric data is collected or stored. Unlocking is a demo 4-digit PIN only.
- **No real obstacle detection.** Walk Scan speaks made-up demo scans only. It does not detect real chairs, steps, doorways or people, and it never replaces a cane, a guide dog, or a support person.
- **Not a medical service.** It gives no medical advice and does not replace a support worker, carer, teacher, or orientation-and-mobility training.
- **Demo / educational only.** No guarantee it will work on any specific glasses model. A developer must adapt it using the glasses maker's own SDK, permissions and safety testing before selling or shipping anything as a real glasses app.

## Setup (5 steps)

1. Download and unzip `smart-glasses-software.zip`.
2. Open `glasses.html` in any modern browser. No server, install, or account needed.
3. Unlock with the demo PIN **1234**.
4. Tap a voice-command button, or press **Quick demo tour** to see every screen.
5. Tap **Blind Mode** and **Scan Ahead — Walk Scan** to try the spoken, large-text features.

## How a developer would adapt it for real glasses

1. Use the glasses maker's own app/SDK and permissions (for Meta glasses, the Meta AI / Meta View app flow) — this starter does not include that, and you must follow that maker's terms.
2. Replace button taps with real voice input (wake word + speech recognition).
3. Replace demo weather/directions with live services and the user's real location, with their permission.
4. Replace “take a photo” with the glasses camera API, and messages/music with the phone's apps, with the user's permission.
5. For blind-assist features, build real scene/obstacle detection with the glasses maker's sensors and safety testing — never face recognition — and test with blind users and orientation-and-mobility professionals before anyone relies on it.
6. Test on the actual glasses model, on-device, before selling or shipping anything as a real glasses app.

## Future-proofing (v1.5.0 — Dec 2026)

- **Version:** 1.5.2. HTML products carry the version in this sheet, in the README, and in a comment at the top of `glasses.html`.
- **How to run it:** open `glasses.html` in a browser — no install, works offline.
- **How to update it:** edit the files in this folder, re-run the checks (see README), then re-zip the folder. Keep the price and the honest limits the same unless you deliberately change them.
- **If a platform changes:** there is no glasses API here — it is a plain-JavaScript browser demo with no frameworks and no external files. Test it in a current Chrome / Firefox / Safari after any browser change.
- **No API keys included:** no key, token, password or account is included. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
