# Walk Scan — Xgo Smart Glasses Software Starter

A **“Scan Ahead”** button in Blind Mode that speaks a demo scan of what is ahead, to help a blind person practise what a glasses companion could sound like when walking. **Demo only — no camera, no real scanning, no real obstacle detection.**

## The important boundary, in plain words

Walk Scan does **not** detect real obstacles. It cannot see a real chair, a real step, a real doorway, or a real person. It only speaks **made-up demo scans** — fixed text that cycles each time you tap the button. It does not change with the real world.

Walk Scan does **not** replace:

- a **cane** (white cane / long cane),
- a **guide dog**,
- a **support person, carer, or orientation-and-mobility instructor**,
- or any real navigation aid.

It is **not** a medical service, and it gives no medical advice.

## How to use it

1. Open `glasses.html` in any modern browser (Chrome, Safari, Firefox, Edge). No install, no account, works offline.
2. Unlock the demo HUD with the demo PIN **1234** (see `BIOMETRIC_NOTE.md` — the PIN is a demo lock only, not a biometric scanner).
3. Tap **“♿ Blind Mode: Off”**. It changes to **“Blind Mode: On”**, the text gets larger, and the Blind Mode panel appears.
4. Tap **“🔍 Scan Ahead — Walk Scan”**. The glasses speak the scan out loud (using your browser's built-in voice, if it has one) **and** show it in large, high-contrast text.
5. Tap it again for the next demo scan. The scans cycle, so you can hear more than one example.

## What the scans say (all made-up demo text)

| Tap | What it says (spoken + large text) |
|---|---|
| 1 | “Walk Scan (demo): clear ahead. The way is clear for about five steps.” |
| 2 | “Walk Scan (demo): a chair is 2 steps ahead, on your left. Step to the right to go around it.” |
| 3 | “Walk Scan (demo): a doorway is ahead, about four steps away, straight ahead.” |
| 4 | “Walk Scan (demo): steps down ahead — take care. Stop, and ask a person nearby or your support person for help.” |
| 5 | “Walk Scan (demo): a table is ahead, on your right, about three steps away.” |
| 6 | Back to scan 1, and the cycle repeats. |

The scans are fixed demo text. They do **not** describe the real room, the real street, or anything really in front of you.

## For a blind person using it

- You do not need to see the screen: every scan is spoken out loud (if your browser has a voice) and shown in large text.
- You do not need to type: Walk Scan is one big button.
- Use it **sitting down, in a safe, familiar room, with a support person nearby** the first time, so you can learn what the button does.
- **Never use this demo to walk somewhere real.** Do not use it to cross a road, go down steps, or find your way in a place you do not know. Use your cane, your guide dog, or a support person for real walking.
- If a scan says “steps down ahead — take care”, that is **pretend**. In real life, always check with your cane, your guide dog, or a person before you move.

## For carers, support workers and teachers

- Try Walk Scan together first, in a safe, familiar room, sitting down.
- Explain clearly: the scans are **pretend**. The glasses in this demo cannot see the real room, the real floor, or real obstacles.
- Practise the habit this demo is *for*: stop, listen, and ask for help before moving — but teach it with real mobility aids, not with this demo.
- If someone feels unsafe, unwell or lost, help them contact a trusted person or a professional support service. This demo cannot call anyone.

## What Walk Scan does NOT do

- Does **not** scan the real world: no camera, no microphone recording, no GPS, no live location, no lidar, no depth sensor.
- Does **not** detect real obstacles, steps, doorways, or people.
- Does **not** recognise, name, or identify any person — no face recognition, no facial-recognition templates.
- Does **not** replace a cane, a guide dog, a support person, or orientation-and-mobility training.
- Is **not** a medical service, and gives no medical advice.
- Gives no guarantee: the spoken scans are made-up demo text, and the browser voice may not be available on every device.

## How a developer would build a real version

A real walk-scan glasses app would need, at minimum:

1. The glasses maker's own SDK, camera/depth sensors and permissions, with the wearer's consent — this starter includes none of that.
2. A real obstacle-detection system (for example, on-device depth sensing or a trusted human assistant service) that is tested for safety — **not** face recognition. Obstacles can be announced (“chair ahead on your left”) without ever identifying who anyone is.
3. Real audio: earphones or the glasses speaker, with clear, short spoken answers, and a “stop and ask for help” behaviour whenever the system is unsure.
4. Safety testing with blind users, orientation-and-mobility professionals, and the glasses maker's own safety review — before anyone relies on it to walk anywhere real.
