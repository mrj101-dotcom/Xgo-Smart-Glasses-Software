# Garland Smart Glasses Software Starter — US$49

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
- **Quick demo tour button:** cycles through the main screens every
  3 seconds — time, weather, directions, translate, timer, music — with
  a stop button, and a step label so a buyer can see what each screen does.
- A command log, so you can see what was tried.
- `VOICE_COMMANDS.md` — 20 example voice commands and what they should do in a real glasses app.
- `config.example.json` — example settings (demo home, units, etc.). No real keys or personal data.

## What it does NOT do

- It is **not** a real smart-glasses app, and it does **not** run on real Meta Ray-Ban / Meta glasses out of the box.
- No camera, microphone, GPS, or live location is used. No photo is taken, nothing is recorded, nothing is sent anywhere.
- Weather and directions are **demo data** (Coolum Beach, 27°C, partly cloudy; a 2.1 km demo route home). They are not live.
- It does not connect to Meta AI, Meta View, or any glasses account, and it is not affiliated with or endorsed by Meta.
- Demo / educational only. No guarantee it will work on any specific glasses model — a developer must adapt it (see below).

## Setup in 5 steps

1. Download and unzip `smart-glasses-software.zip`.
2. Open `glasses.html` in any modern browser (Chrome, Safari, Firefox, Edge). No server, install, or account needed.
3. You will see the HUD with time, demo weather, and demo directions.
4. Tap a voice-command button (e.g. "Directions home") and read the simulated glasses reply.
5. Try the **Quick demo tour** button to cycle through time, weather, directions, translate, timer and music, and try the **Settings** panel (brightness, text size, metric/imperial).
6. Edit the demo data in the file to make it your own — see "How a developer would adapt it" below.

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

## Future-proofing (v1.1.0 — Dec 2026)

- **Version:** 1.1.0. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open glasses.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** There is no glasses API here: it is a browser HUD demo. If browsers change, test it in a current Chrome / Firefox / Safari; the code is plain JavaScript with no frameworks or external files.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.
