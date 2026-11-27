GYM COACH — MOBILE WEB APP
==========================

WHAT'S INCLUDED
- The 4-week, 3-day-per-week gym schedule from your Gym day plan.html.
- Mobile-friendly workout days, set checkboxes and daily habit checklists.
- Camera-assisted pose skeleton and conservative movement cues for:
  * Goblet squat
  * Plank
  * Dumbbell Romanian deadlift
  * Glute bridge
  * Dumbbell shoulder press
  * Push-up (side-view elbow and body-line estimates, rough rep counting, optional spoken cues)
- For other listed exercises it shows your setup reminders and general camera tracking, but does not claim detailed technique analysis.
- Your workout ticks are saved in this browser on this device. Use Guide > Export progress backup periodically; imports merge with current progress.

IMPORTANT: CAMERA ACCESS REQUIRES HTTPS
---------------------------------------
Opening index.html directly from a phone's Downloads folder usually will NOT allow camera access.
Host this folder on an HTTPS static host, then open the HTTPS URL on your phone.

EASIEST DEPLOYMENT: GITHUB PAGES
--------------------------------
1. Create a new GitHub repository (for example: gym-coach-mobile).
2. Upload all files and folders from this package (index.html, manifest.webmanifest, sw.js, assets/).
3. In the repository, open Settings > Pages.
4. Choose Deploy from a branch, select the codex branch and / (root), then Save.
5. Wait for GitHub Pages to publish the site. Open the generated HTTPS URL on your phone.
6. Android: open the URL in Chrome > menu (three dots) > Install app / Add to Home screen.
   iPhone: open the URL in Safari > Share > Add to Home Screen.

FIRST USE
---------
- The service worker checks the network first for app files and falls back to cached app files when offline. A successful redeploy should update the app when it is next opened online.
- Keep internet access on the first time you open Form Coach. The MediaPipe JS package,
  WebAssembly files and pose model are loaded from jsDelivr and Google-hosted model storage.
- Allow camera permission when prompted.
- Use a stable phone stand, good lighting and a clear background.
- Select the correct camera angle shown in the app. Keep your full body visible.

SAFETY & LIMITATIONS
--------------------
- This is a prototype and not a certified exercise-form validator, medical device or personal trainer.
- Pose tracking estimates visible body landmarks. It cannot reliably assess all joints, spinal
  neutrality, machine setup, actual resistance, pain, balance under load or injury risk.
- The live stream is processed in the browser; this app does not upload or save camera footage.
- Workout progress is stored in unencrypted browser storage. Browser storage can be cleared, and GitHub Pages projects under the same account share an origin; do not store sensitive information.
  The third-party model/runtime files are downloaded when needed. MediaPipe's own privacy notice
  describes on-device input processing and separate API usage metrics.
- Ask a qualified gym trainer to demonstrate and check each exercise, especially machine setup,
  before adding weight. Stop if you feel pain, dizziness, chest discomfort or unusual breathlessness.

TECH
----
Plain HTML/CSS/JavaScript PWA. MediaPipe Tasks Vision 1.2.3 Pose Landmarker Lite.
