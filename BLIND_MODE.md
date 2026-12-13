# Blind Mode — Xgo Smart Glasses Software Starter

A spoken, large-text mode for people who are blind or have low vision, so they can try what a glasses companion could sound like. **Demo only — no camera, no face recognition, no identification.**

## The important boundary, in plain words

Blind Mode does **not** recognise or identify any person. It never says who someone is, never uses a name, never matches a face, and never builds a facial-recognition template. It only says, in made-up demo scenes, whether *a person* is nearby — for example: “a person is in front of you, about two steps away. I do not know who they are.”

There is no camera in this demo at all. Nothing is recorded, nothing is sent anywhere, and no real person is detected.

## How to turn it on

1. Open `glasses.html` in any modern browser (Chrome, Safari, Firefox, Edge). No install, no account, works offline.
2. Tap **“♿ Blind Mode: Off”**. It changes to **“Blind Mode: On”**, the text gets larger, the contrast gets stronger, and the Blind Mode panel appears.
3. Tap a big button. The glasses speak the answer out loud (using your browser's built-in voice, if it has one) **and** show it in large text.
4. Tap **“🔊 Voice: On”** to turn the spoken voice off — answers are then shown in large text only.
5. Tap **“Blind Mode: On”** again to turn it off.

## What the big buttons say (all made-up demo scenes)

| Button | What it says (spoken + large text) |
|---|---|
| What is around me? | Cycles through 3 demo scenes: a table on the left / a chair on the right / a doorway ahead; a hallway; a kitchen. |
| Is anyone near me? | Cycles through demo presence alerts: a person in front of you, about two steps away; a person on your left; or no one near you. Never a name. |
| What is ahead of me? | Cycles through demo scenes: a doorway ahead; a chair ahead on the left; a wall ahead. |
| Where is the door? | “The door is ahead of you, on your right, about three steps away.” (demo scene) |
| What time is it? | Your device time, spoken. |
| I need help | “Stay where you are and call out to a person nearby, or call a trusted person or support worker. This demo cannot call anyone for you.” |

The scenes cycle so a buyer can hear more than one example. They are fixed demo text — they do not change with the real world.

## For a blind person using it

- You do not need to see the screen: every Blind Mode answer is spoken out loud (if your browser has a voice) and shown in large, high-contrast text.
- You do not need to type: every action is a big button.
- The voice is your browser's built-in voice (`speechSynthesis`), at a slow rate. If your browser has no voice, the large text is the fallback — nothing breaks.
- Keep the volume up, and use it with a support person, carer, teacher or friend the first time, so they can help you find the buttons.

## For carers, support workers and teachers

- Try Blind Mode together first, in a safe, familiar room.
- Explain clearly: the scenes are **pretend**. The glasses in this demo cannot see the real room, the real doorway, or real people.
- Do not use this demo to navigate a real place, cross a road, or find a real person. Use a cane, a guide dog, or a support person for real navigation.
- If someone feels unsafe, unwell or lost, help them contact a trusted person or a professional support service. This demo cannot call anyone.

## What Blind Mode does NOT do

- Does **not** recognise, name, or identify any person — no face recognition, no facial-recognition templates, no camera.
- Does **not** see the real world: no camera, no microphone recording, no GPS, no live location.
- Does **not** replace a guide dog, a cane, a support person, or orientation-and-mobility training.
- Is **not** a medical service, and gives no medical advice.
- Gives no guarantee: the spoken scenes are made-up demo text, and the browser voice may not be available on every device.

## How a developer would build a real version

A real blind-assist glasses app would need, at minimum:

1. The glasses maker's own SDK, camera and permissions, with the wearer's consent — this starter includes none of that.
2. A real scene-description system (for example, an on-device object/doorway detector, or a trusted human assistant service) — **not** face recognition. Presence can be announced (“a person is nearby”) without ever identifying who they are.
3. Real audio: earphones or the glasses speaker, with clear, short spoken answers.
4. Privacy by design: no recording of bystanders without consent, no storing of faces, and clear on-device indicators when the camera is on.
5. Testing with blind and low-vision users, and with orientation-and-mobility professionals, before anyone relies on it.

Do not ship anything that claims to identify people by face. That is a privacy risk, and it is not what this product does.
