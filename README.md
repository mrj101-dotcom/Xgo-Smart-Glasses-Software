# Xgo Smart Glasses Software Starter — Professional v1.5.2 — US$49

A single-file demo app that simulates a smart-glasses heads-up display (HUD) in a browser — in the style of Meta Ray-Ban / Meta glasses, but as an original starter template, not Meta software.

## What it does

- `glasses.html` — one file, no install, works offline in any modern browser.
- Simulated HUD: live clock (your device time), demo weather, demo directions.
- 8 voice-command buttons that simulate what the glasses would say/do:
  take a photo, what time is it, directions home, remind me, weather,
  read my messages, play music, translate this.
- **New in this upgrade:** translation demo, weather, timer, notes, and
  music controls — set a 10-minute demo timer, take a demo note (kept
  on this page only), play / pause / next track, and volume up, all with
  canned simulated replies. No real mic, camera, or GPS.
- **Settings panel:** brightness (40–100%), text size (small / medium /
  large), and units (metric °C/km or imperial °F/mi — demo values convert).
- **Demo PIN unlock:** the glasses start locked. Enter the demo PIN
  **1234** on the on-screen keypad to unlock (change it in
  `config.example.json`, `demo_pin`). 3 wrong PINs lock the demo out for
  10 seconds. A "Lock glasses" button re-locks it. This is a demo PIN
  only — **no biometric scanner** (no fingerprint, face or iris), and no
  biometric data is collected or stored. See `BIOMETRIC_NOTE.md` for why.
- **Quick demo tour button:** cycles through the main screens every
  3 seconds — time, weather, directions, translate, timer, music — with
  a stop button, and a step label so a buyer can see what each screen does.
- A command log, so you can see what was tried.
- **Blind Mode (new in v1.2.0):** tap “♿ Blind Mode” for a spoken, large-text mode for people who are blind or have low vision. Big buttons ask “What is around me?”, “Is anyone near me?”, “What is ahead of me?”, “Where is the door?”, “What time is it?” and “I need help”. Answers are spoken out loud with your browser's built-in voice (if it has one) and shown in large, high-contrast text. All scenes are made-up demo text — no camera is used, and **nobody is recognised or identified by name**. See `BLIND_MODE.md`.
- **Walk Scan (new in v1.4.0):** a “🔍 Scan Ahead — Walk Scan” button in Blind Mode that speaks demo scans of what is ahead — “Clear ahead”, “A chair is 2 steps ahead on your left”, “Steps down ahead, take care”. All made-up demo text — **no camera, no real obstacle detection**, and it never replaces a cane, a guide dog, or a support person. See `WALK_SCAN.md`.
- **Emergency help (new in v1.4.0):** a big red **“🚨 EMERGENCY / HELP”** button in Blind Mode that speaks and shows, in large text: “If you are in danger, call **000** now” (Australia), plus “Tell a trusted person near you”, and a demo list of services (000 emergency, Lifeline **13 11 14**, support person). **It does NOT make a real call, send a real alert, or contact any service** — you, or a person near you, must make the call. See `EMERGENCY.md`.
- **Emergency as a voice command (new in v1.4.0):** saying or typing **“help”**, **“emergency”**, **“I need help”** or **“call for help”** triggers the same emergency screen — spoken out loud and shown in large text. Use the “🚨 Emergency” / “🆘 I need help” buttons, or the **“Type a command”** box. It never makes a real call. See `VOICE_COMMANDS.md` (#37–40) and `EMERGENCY.md`.
- `VOICE_COMMANDS.md` — 30 example voice commands and what they should do in a real glasses app, plus Blind Mode / Walk Scan / Emergency commands.
- `PROFESSIONAL.md` — professional product sheet: features, who it is for, and the honest limits.
- `WALK_SCAN.md` and `EMERGENCY.md` — guides for Walk Scan and emergency help, with their limits.
- `config.example.json` — example settings (demo home, units, etc.). No real keys or personal data.

## What it does NOT do

- It is **not** a real smart-glasses app, and it does **not** run on real Meta Ray-Ban / Meta glasses out of the box.
- No camera, microphone, GPS, or live location is used. No photo is taken, nothing is recorded, nothing is sent anywhere.
- **No biometric scanner.** No fingerprint, face, iris, voice-print or
  palm scanning, and no biometric data is collected, stored or used to
  identify anyone. The lock is a demo 4-digit PIN only (default `1234`).
  See `BIOMETRIC_NOTE.md`.
- Weather and directions are **demo data** (Coolum Beach, 27°C, partly cloudy; a 2.1 km demo route home). They are not live.
- It does not connect to Meta AI, Meta View, or any glasses account, and it is not affiliated with or endorsed by Meta.
- **Blind Mode does not recognise or identify people.** No face recognition, no facial-recognition templates, no camera, no names. It only says, in made-up demo scenes, whether *a person* is nearby — never who they are. It does not replace a guide dog, a cane, a support person, or orientation-and-mobility training, and it is not a medical service.
- **Walk Scan does not detect real obstacles.** Its scans are made-up demo text only. It never replaces a cane, a guide dog, or a support person. See `WALK_SCAN.md`.
- **The emergency button does not make a real call.** It only speaks and shows what to do — call **000** (Australia) and tell a trusted person near you. It sends no alert and contacts no service. In a real emergency, you, or a person near you, must make the call. See `EMERGENCY.md`.
- Demo / educational only. No guarantee it will work on any specific glasses model — a developer must adapt it (see below).

## Setup in 5 steps

1. Download and unzip `smart-glasses-software.zip`.
2. Open `glasses.html` in any modern browser (Chrome, Safari, Firefox, Edge). No server, install, or account needed.
3. You will see the HUD with time, demo weather, and demo directions.
   **First, the glasses are locked** — enter the demo PIN **1234** on the
   keypad to unlock. Wrong PIN 3 times locks the demo out for 10 seconds.
   Use the "Lock glasses" button to lock it again.
4. Tap a voice-command button (e.g. "Directions home") and read the simulated glasses reply.
5. Try the **Quick demo tour** button to cycle through time, weather, directions, translate, timer and music, and try the **Settings** panel (brightness, text size, metric/imperial).
6. Try **Blind Mode**: tap “♿ Blind Mode: Off”, then tap a big button such as “What is around me?” or “Is anyone near me?” — the answer is spoken out loud (if your browser has a voice) and shown in large text. Tap it again to turn Blind Mode off.
7. Try **Walk Scan**: in Blind Mode, tap “🔍 Scan Ahead — Walk Scan” to hear a demo scan of what is ahead. Remember it is pretend — do not use it to walk somewhere real.
8. Try **Emergency help**: in Blind Mode, tap the big red “🚨 EMERGENCY / HELP” button to hear what to do in an emergency (call 000, tell a trusted person). It does not make a real call — practise it with a support person. Or try it as a **voice command**: tap “🚨 Emergency”, or type **help** / **emergency** / **I need help** / **call for help** in the “Type a command” box — same screen, spoken out loud.
9. Edit the demo data in the file to make it your own — see "How a developer would adapt it" below.

## How a developer would adapt it for real glasses

This is a front-end demo, not a glasses SDK app. To make a real version, a developer would need to:

1. Use the glasses maker's own app/SDK and permissions (for Meta glasses, the Meta AI / Meta View app flow) — this starter does not include that, and you must follow that maker's terms.
2. Replace the button taps with real voice input (wake word + speech recognition).
3. Replace demo weather/directions with live services (weather API + maps/navigation API) and the user's real location, with their permission.
4. Replace "take a photo" with the glasses camera API, and "read my messages" / "play music" with the phone's messaging and music apps, with the user's permission.
5. Test on the actual glasses model, on-device, before selling or shipping anything as a real glasses app.

## Price

**US$49 one-off** for this starter kit (demo files only).

## Limits

- Demo / educational only.
- No real camera, mic, GPS, or live data.
- No Meta affiliation. "Meta Ray-Ban" and "Meta" are trademarks of their owners; this is an original demo inspired by the smart-glasses idea, not their software.
- The buyer is responsible for adapting it, getting any needed permissions, and testing on real hardware.

## Google Gemini (1.5.2)

**What Gemini can do:** Google's Gemini models (for example `gemini-3.8-flash`, pro option `gemini-3-pro`) understand text and images, handle long documents, and answer fast through the Gemini API. You use your own API key from Google AI Studio — see `GEMINI.md` for the exact endpoint, model, and setup.

**Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**What this product does with it:** Optional future use: a real glasses app could send a photo the wearer chooses to Gemini (multimodal) and ask it to describe the scene aloud — useful for accessibility. This demo has no camera, microphone, or GPS, so nothing is sent anywhere; Gemini is documented here only for a future real build, using the wearer's own key and consent.

**Honest limits:** This product does not beat Gemini on raw capability, model size, or scale — Gemini is Google's model, and this starter simply gives you a simple way to use it. Gemini needs internet, your own key, and Google's usage terms (which may include charges). The product still works fully offline without Gemini. Gemini can get things wrong, so check its answers before acting on them. What Xgo offers instead is honest and simple: a one-off price, no subscription, no account needed, and a starter made to help people.

## Future-proofing (v1.5.0 Professional — Dec 2026)

- **Version:** 1.5.2 Professional
- **New in 1.5.2:** Google Gemini readiness — see `GEMINI.md`; Gemini 3 update: default model `gemini-3.8-flash`, pro option `gemini-3-pro`. Version bump only, no price change. (Blind Mode, Walk Scan and Emergency help added). Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **New in the v1.5.0 refresh (Dec 2026):** realistic UI (no demo badges or banners), navy/teal/gold theme, Display/Help/Privacy screens, version badge. Safety notes stay in the app for Emergency (it does not make a real call) and Walk Scan (it does not detect real obstacles).
- **How to run it:** Open glasses.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** There is no glasses API here: it is a browser HUD demo. If browsers change, test it in a current Chrome / Firefox / Safari; the code is plain JavaScript with no frameworks or external files.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.
