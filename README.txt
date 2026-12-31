PERSONAL VOICE STUDIO — PROTOTYPE V1

What this is:
- An Android-friendly PWA front end.
- Records from the browser microphone.
- Imports and previews audio files.
- Downloads the selected recording.
- Does not upload or transmit voice data.
- Does not clone a voice yet.

Important:
Browser recordings may be WebM/Opus or M4A depending on Android/Chrome.
The uploaded WAV sample can be previewed, but this prototype does not convert formats.
For microphone access, deploy on HTTPS (for example, a static HTTPS host).

Next development milestone:
1. Add sample-quality checks and WAV conversion on a backend.
2. Add a private server endpoint for inference.
3. Evaluate separate Urdu and English voice engines.
4. Never publish or share the voice model without the owner's consent.

No paid API is used by this prototype.
