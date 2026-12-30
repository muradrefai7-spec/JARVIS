# JARVIS (not yet compiled for Android or device-tested)

## 1. Backend (Node 18+)
`GEMINI_API_KEY=... APP_SECRET=long-random-text node server/server.mjs`
Host it behind HTTPS (the app refuses plain HTTP). Optional: MODEL=<current Live model>.

## 2. Build the APK
GitHub: upload this folder (including .github) to a private repository, open Actions > APK,
download jarvis-debug-apk.
Android Studio: first download vosk-model-small-en-us-0.15 from alphacephei.com/vosk/models,
put its contents in app/src/main/assets/model, add a text file named `uuid` there, then Build APK.

## 3. Phone
Install, enter the backend URL and secret, tap Start, allow microphone and notifications,
then tap "Allow actions from background".
Infinix/XOS (menu names vary by version): App info > Battery > Unrestricted;
enable Auto-start in Phone Master; lock JARVIS in Recents.
After a reboot or force stop, open the app and tap Start again.

Sideloaded apps may need App info > menu > Allow restricted settings before Accessibility can be enabled.
APP_SECRET must be 32+ characters. Default MODEL is gemini-live-1.

## Behaviour
"Shutdown system" or "أطفئ النظام" ends the Gemini session and returns to wake standby. Only Stop ends the service.

## Acceptance test (NOT yet run on a device)
Start; minimize; "Hey Jarvis"; hear "Yes, I'm listening"; talk in Arabic; ask to open WhatsApp
(needs Accessibility, else tap the notification); "أطفئ النظام"; "Hey Jarvis" again.

## Arabic wake word
Not supported. Official Vosk Arabic models (alphacephei.com/vosk/models) are 318 MB and 1.3 GB, not small
mobile models. Third-party small ones are unevaluated. Say "Hey Jarvis", then speak Arabic.

## Incomplete
APK build unverified; Arabic wake word; WhatsApp messaging and in-app screen control; reading notifications;
direct calling; "Good evening" greeting; per-user backend accounts and token config locking;
rate limits reset on restart and see only the proxy address behind a proxy; instrumented/device tests.
