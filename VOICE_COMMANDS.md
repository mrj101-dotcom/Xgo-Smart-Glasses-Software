# Voice Commands — 30 Examples + Blind Mode / Walk Scan / Emergency Voice Commands

These are example voice commands for a smart-glasses app. In this starter kit they are **simulated** by buttons in `glasses.html`. In a real glasses app, each one would be a spoken command, handled by the glasses maker's voice system, with the user's permission.

| # | Say | What it should do in a real glasses app |
|---|-----|------------------------------------------|
| 1 | "Hey Xgo, what time is it?" | Speak the current time. |
| 2 | "Hey Xgo, take a photo" | Capture a photo from the glasses camera and save it to the phone. |
| 3 | "Hey Xgo, record a video" | Start/stop a short video from the glasses camera. |
| 4 | "Hey Xgo, directions home" | Start turn-by-turn directions home, shown in the HUD. |
| 5 | "Hey Xgo, directions to Coolum Beach" | Start directions to that place. |
| 6 | "Hey Xgo, what's the weather?" | Speak today's weather for the current location. |
| 7 | "Hey Xgo, will it rain today?" | Speak the rain chance for today. |
| 8 | "Hey Xgo, remind me to call Jess at 6" | Create a reminder for 6:00 pm. |
| 9 | "Hey Xgo, remind me to buy milk" | Add "buy milk" to the shopping list / reminders. |
| 10 | "Hey Xgo, read my messages" | Read the latest message aloud. |
| 11 | "Hey Xgo, reply yes, sounds good" | Send a short reply to the last message. |
| 12 | "Hey Xgo, call Kiara" | Start a call to that contact, with confirmation. |
| 13 | "Hey Xgo, play my Late Night House playlist" | Start music playback on the phone. |
| 14 | "Hey Xgo, pause the music" | Pause playback. |
| 15 | "Hey Xgo, volume up" | Raise the volume one step. |
| 16 | "Hey Xgo, translate this" | Translate the text the wearer is looking at. |
| 17 | "Hey Xgo, what am I looking at?" | Describe the scene in front of the wearer. |
| 18 | "Hey Xgo, how many calories is this?" | Estimate calories for the food in view (a guess, not medical advice). |
| 19 | "Hey Xgo, set a timer for 10 minutes" | Start a simulated 10-minute demo timer on the page. |
| 20 | "Hey Xgo, stop listening" | Pause voice listening until the wake word is said again. |
| 21 | "Hey Xgo, translate 'hello' to French" | Simulated translation demo: "Bonjour" (demo reply in the HUD). |
| 22 | "Hey Xgo, translate this sign" | Simulated translation of the text in view (demo reply). |
| 23 | "Hey Xgo, what's the weather in Coolum?" | Speak the demo weather: 27°C, partly cloudy (demo data). |
| 24 | "Hey Xgo, lock the glasses" | Lock the demo HUD again (demo PIN needed to unlock). |
| 25 | "Hey Xgo, take a note — buy milk" | Save a demo note, shown under the glasses reply (page only). |
| 26 | "Hey Xgo, play music" | Simulated playback of the demo Late Night House playlist. |
| 27 | "Hey Xgo, next track" | Simulated next track in the demo playlist. |
| 28 | "Hey Xgo, volume up" | Simulated volume up, one step (max 10). |
| 29 | "Hey Xgo, pause the music" | Simulated pause. |
| 30 | "Hey Xgo, show me the demo tour" | Start the Quick demo tour, cycling through the main screens. |

## Blind Mode commands (v1.2.0 — demo scenes only, no camera, no identification)

| # | Say / tap | What it does in this demo |
|---|-----------|---------------------------|
| 31 | "Hey Xgo, what is around me?" | Speaks a made-up demo scene (table / chair / doorway, hallway, or kitchen). |
| 32 | "Hey Xgo, is anyone near me?" | Speaks a demo presence alert — "a person is in front of you" — never a name, never an identity. |
| 33 | "Hey Xgo, what is ahead of me?" | Speaks a made-up demo scene (doorway ahead, chair ahead, or wall ahead). |
| 34 | "Hey Xgo, where is the door?" | Speaks the demo door location: ahead, on the right, about three steps away. |
| 35 | "Hey Xgo, what time is it?" | Speaks your device time. |
| 36 | "Hey Xgo, I need help" | Speaks a help message: stay put and call out to a person nearby, or call a trusted person. This demo cannot call anyone. |
| 37 | "Hey Xgo, emergency" | Emergency voice command: speaks "If you are in danger, call 000 now" (Australia), plus Lifeline 13 11 14 and "tell a trusted person near you". This demo does NOT make a real call or send a real alert. |
| 38 | "Hey Xgo, I need help" | Emergency voice command: same emergency screen as "emergency" — spoken out loud and shown in large text. This demo does NOT make a real call. |
| 39 | "Hey Xgo, call for help" | Emergency voice command: same emergency screen — call 000 now (Australia), tell a trusted person near you. This demo does NOT make a real call. |
| 40 | "Hey Xgo, help" | Emergency voice command: same emergency screen. Typing "help" in the "Type a command" box does the same thing. |
| 41 | "Hey Xgo, scan ahead" | Walk Scan: speaks a made-up demo scan — "Clear ahead", "A chair is 2 steps ahead on your left", or "Steps down ahead, take care". No camera, no real obstacle detection. |

## Emergency as a voice command (v1.5.0)

Saying **or typing** any of these triggers the same emergency screen — spoken out loud (if the browser has a voice) and shown in large text:

- "emergency" · "help" · "I need help" · "call for help" · "call 000"

Use the **"🚨 Emergency"** button, the **"🆘 I need help"** button, or the **"Type a command"** box in `glasses.html` to try it. It always shows the same message: call **000** now (Australia), tell a trusted person near you, Lifeline **13 11 14** — and it always says clearly that **this demo does NOT make a real call, send a real alert, or contact any service**. In a real emergency, you, or a person near you, must make the call. See `EMERGENCY.md`.

## Notes for developers

- Always confirm before sending a message, making a call, or spending money.
- Never record audio or video without the wearer's and bystanders' knowledge where the law requires it, and follow the glasses maker's privacy rules.
- Keep replies short — glasses are for quick answers, not long reading.
- If a command is unclear, ask one short clarifying question instead of guessing.
