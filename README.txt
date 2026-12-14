MAYA OS Web v1.0

CONTENTS
- index.html: main web assistant
- manifest.json: installable web app metadata
- sw.js: basic offline shell cache

SETUP
1. Extract this ZIP.
2. Upload all three files to the root of your GitHub repository.
3. GitHub: Repository > Settings > Pages > Deploy from branch > main > /(root) > Save.
4. Open the HTTPS GitHub Pages URL in current Chrome.
5. Allow microphone permission and tap Start Listening once.
6. Say “Maya” or “Hey Maya”, then speak your request.

IMPORTANT LIMITATIONS
- This is a browser prototype, not a native Android app.
- A user gesture (Start Listening) is required to begin microphone capture.
- It may keep listening while the page stays open and active, if the browser supports continuous SpeechRecognition.
- It cannot guarantee listening while screen locked, in background, or after Chrome closes.
- Browser SpeechRecognition may use an online service. If it shows “network” error, this app cannot bypass a failed/unavailable speech service.
- The current emotion feature is a rough text-keyword estimate, NOT real acoustic voice emotion detection. Reliable acoustic emotion analysis needs access to raw audio plus a suitable model.
- Replies are local demo responses, not a connected generative AI. Do not place private API keys in public GitHub files.
- Voice gender and language depend on voices installed on the Android device. Pitch/rate are adjusted to sound expressive but cannot guarantee a specific female voice.
- The “Maya” wake phrase is recognized through speech-to-text, not a dedicated low-power wake-word engine; false triggers and missed triggers are possible.
