# Biometric note — why there is no biometric scanner in this product

## Short answer

This product has **no biometric scanner**. There is no fingerprint, face,
iris, voice-print or palm scanner in it, and it **does not collect, store,
or identify anyone by biometric data**.

Instead, the glasses have a simple **demo PIN unlock**: enter the 4-digit
demo PIN `1234` (changeable in `config.example.json`, `demo_pin`) to unlock
the demo HUD. The PIN lives only in the page, nothing is stored, and
unlocking only shows the demo screen. That is a demo lock, not security
for real glasses.

## Why no real biometrics

1. **Biometric data is sensitive and permanent.** You cannot change a
   fingerprint or a face the way you can change a password. If biometric
   data is leaked or misused, the harm cannot be undone.
2. **Consent is required.** Scanning someone's face, fingerprint or iris
   to identify them needs that person's informed consent, and clear rules
   about what is stored, where, for how long, and who can see it.
3. **Identification is a privacy risk.** A scanner that names people —
   especially without their knowledge — can be used to track, profile or
   target them. This product is built to help people, not to watch them.
4. **It needs real security work.** A real biometric system needs secure
   hardware, encrypted storage, liveness checks (so a photo cannot fool
   it), and a professional security audit before it touches any real
   person's data. A single HTML demo file cannot provide any of that.
5. **Laws differ by place.** Biometric privacy law (for example, rules
   in Australia, the EU and several US states) places strict limits on
   collecting and using biometric data. A product that gets this wrong
   can face fines, takedowns and legal claims.

## What a real product would need first

Before any real biometric feature is added, a real product would need:

- A clear, lawful purpose and the person's informed consent.
- Data stored on the device only, encrypted, never sent to a server
  unless the person agrees and the law allows it.
- A way for the person to opt out, delete their data, and use a PIN
  instead.
- Liveness and anti-spoofing checks, and a professional security audit.
- Legal advice in the country where it will be sold.

None of that is in this starter kit, and none of it should be added
by editing this demo file.

## What is in this product instead

- **Demo PIN unlock** (`1234`, changeable in config) — a simple lock
  screen for the demo, with a 3-try lockout of 10 seconds after 3
  wrong PINs. Demo only.
- **Blind Mode** — spoken demo scene descriptions that say a person is
  nearby, but never name or identify anyone. See `BLIND_MODE.md`.
- **No camera, microphone, GPS or account** — this demo asks for none
  of those, and sends nothing anywhere.

## If a buyer asks for biometrics

Tell them plainly: this kit does not include it, and adding it is a
separate, professional job — with legal advice, consent flows, secure
hardware and an audit — not a feature to bolt onto a demo.
