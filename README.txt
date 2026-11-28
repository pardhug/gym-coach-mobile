GYM COACH — MOBILE WEB APP
==========================

WHAT'S INCLUDED
- A reusable 4-week, 3-day-per-week beginner gym schedule.
- Mobile-friendly workout days, set checkboxes and daily habit checklists.
- Camera-assisted pose skeleton and conservative movement cues for:
  * Goblet squat
  * Plank
  * Dumbbell Romanian deadlift
  * Glute bridge
  * Dumbbell shoulder press
  * Push-up (side-view elbow and body-line estimates, rough rep counting, optional spoken cues)
- For other listed exercises it shows your setup reminders and general camera tracking, but does not claim detailed technique analysis.
- Workout ticks and the plan start date are saved in this browser on this device.
- Use Guide > Export progress backup periodically; imports merge with current progress.
- Export a backup before changing devices or browsers.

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
- Pose inference runs in this browser; app code does not upload or save camera footage. Runtime and model files load from jsDelivr and Google storage, whose servers receive normal asset requests.
- Workout ticks stay in this browser in unencrypted local storage. Browsers can clear this data, and GitHub Pages projects under the same account share an origin. Avoid sensitive data.
- Ask a qualified gym trainer to demonstrate and check each exercise, especially machine setup,
  before adding weight. Stop if you feel pain, dizziness, chest discomfort or unusual breathlessness.

TECH
----
Plain HTML/CSS/JavaScript PWA. MediaPipe Tasks Vision 1.2.3 Pose Landmarker Lite. See THIRD_PARTY_NOTICES.md for its runtime and model license references.

SOURCE CODE VISIBILITY
----------------------
The app is a static HTML/JavaScript site. Visitors can inspect code delivered to their browser even if the source repository is private. A private repository restricts direct Git access; it does not hide client-side code. This project has no open-source license and grants no general reuse permission.

Earlier public commits in this repository contain personalized body-scan guidance. The current app has been generalized, but a cleanup commit does not remove that data from Git history. Do not promote this existing repository as a clean public source until its history and visibility are handled. Existing clones or forks cannot be recalled.

REPOSITORY AND SITE VISIBILITY
-------------------------------
GitHub Pages on GitHub Free requires a public source repository. Eligible paid plans can publish a public Pages site from a private repository. On GitHub Free, making this repo private would unpublish the current site. Confirm the account plan and Pages visibility before changing repository visibility.
