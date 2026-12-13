# Emergency Help — Xgo Smart Glasses Software Starter

A big red **“EMERGENCY / HELP”** button in Blind Mode that speaks and shows, in large text, what to do in an emergency. **Demo only — it does NOT make a real call, does NOT send a real alert, and does NOT contact any service.**

## The important boundary, in plain words

**This demo cannot call anyone for you.** Tapping EMERGENCY / HELP does not call 000, does not call Lifeline, does not call your support person, and does not send an alert to anyone. It only **tells you** what to do — in spoken words and large text — so you can practise what to say and do.

In a real emergency, **you, or a person near you, must make the call.**

## What the button says (spoken + large text)

> “EMERGENCY (demo — this does NOT make a call). If you are in danger, call **000** now, Australia. Tell a trusted person near you. Services: **000** for emergency, **Lifeline 13 11 14**, or call your support person. This demo cannot call anyone for you — you, or a person near you, must make the call.”

The numbers are Australian. If you are in another country, use that country's emergency number instead — this demo does not know where you are, and it does not dial anything.

## How to use it

1. Open `glasses.html` in any modern browser (Chrome, Safari, Firefox, Edge). No install, no account, works offline.
2. Unlock the demo HUD with the demo PIN **1234**.
3. Tap **“♿ Blind Mode: Off”**. It changes to **“Blind Mode: On”**, the text gets larger, and the Blind Mode panel appears.
4. Tap the big red **“🚨 EMERGENCY / HELP”** button. The glasses speak the emergency message out loud (using your browser's built-in voice, if it has one) **and** show it in large, high-contrast text.
5. Practise it with a support person, carer, teacher or friend, so you know what to do if a real emergency happens.

## What to do in a real emergency

1. **If you are in danger, call 000 now** (Australia). Say where you are, what has happened, and what help you need. Stay on the phone until the operator tells you to hang up.
2. **Tell a trusted person near you.** Call out, or ask a person nearby to help you and to call 000 for you.
3. **Call your support person** — a family member, friend, carer or support worker — and tell them what has happened and where you are.
4. **If you feel unsafe, unwell, or you are thinking of harming yourself, call Lifeline on 13 11 14** (Australia, 24 hours), or call 000 if it is an emergency.
5. **Stay where you are** if it is safe to do so, and wait for help. Do not try to walk somewhere new on your own in an emergency — use your cane, your guide dog, or a person to help you.

## For a blind person using it

- You do not need to see the screen: the emergency message is spoken out loud (if your browser has a voice) and shown in large text.
- You do not need to type: EMERGENCY / HELP is one big red button.
- **Practise it before you need it.** Tap the button with a support person, and practise saying “I need help, please call 000” out loud.
- **Do not rely on this demo in a real emergency.** It cannot call anyone, it cannot hear you, and it cannot tell anyone where you are. Your phone, your voice, and the people near you are what get help in a real emergency.

## For carers, support workers and teachers

- Practise the emergency button together, in a safe place, before it is ever needed.
- Explain clearly: the button is **pretend**. It teaches what to do — it does not do it for you.
- Make sure the person knows their own real emergency plan: their support person's name and phone number, their address, and how to call 000 from their own phone.
- Write the real numbers down somewhere the person can reach — on their phone, on a card in their pocket, or with their support person — not only in this demo.
- If someone is in danger, unwell, or at risk right now, **call 000 yourself** — do not wait for a demo, an app, or a device to do it.

## What the emergency button does NOT do

- Does **not** make a real phone call to 000, Lifeline, or anyone else.
- Does **not** send a real alert, text message, or location to any service or person.
- Does **not** know where you are: no GPS, no live location, no camera, no microphone recording.
- Does **not** replace calling emergency services yourself, or asking a person near you to call.
- Is **not** a medical service, and gives no medical advice.
- Gives no guarantee: the spoken message is fixed demo text, and the browser voice may not be available on every device.

## How a developer would build a real version

A real emergency feature in glasses would need, at minimum:

1. The glasses maker's own SDK and phone connection, with the wearer's consent — this starter includes none of that.
2. A real, tested way to call emergency services from the glasses or the paired phone (for example, a voice command that dials 000, with a spoken confirmation first) — built and tested with the glasses maker's safety review.
3. Real location sharing, only with the wearer's permission, so emergency services can find them.
4. Clear spoken feedback at every step (“Calling 000 now”, “Call connected”), and a way to cancel before dialling.
5. Testing with blind users, support workers, and emergency-services guidance — before anyone relies on it in a real emergency.
