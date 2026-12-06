# J.A.R.V.I.S — Android AI voice assistant

Personal voice assistant for Android. **Stage 1:** tap the glowing orb, speak (English or Malayalam),
and JARVIS answers out loud using Google Gemini (with web search) and an ElevenLabs voice.

> **Project status:** These setup files alone are not a complete Android app. The Android app module,
> source code, and GitHub Actions workflow still need to be added before an APK can be built.

## First launch (once the app is added)
Open **Settings** and paste your keys, or import a local `keys.properties` file from the phone.
Keys should be stored encrypted on-device and must never be committed to this repository.

| Key | Where to get it |
|---|---|
| Gemini API key | Google AI Studio |
| ElevenLabs API key (optional) | ElevenLabs profile → API keys |

## Security
`keys.properties` is git-ignored. Never commit real keys. If a key has been shared or leaked, revoke it and generate a replacement.

## Roadmap
1. Voice conversation + search (tap-to-talk)
2. Wake word and phone actions (flashlight, volume, alarms, apps)
3. Memory you can review and delete
4. Futuristic dashboard (clock, battery, weather)
5. Camera, PC link, smart home, offline
