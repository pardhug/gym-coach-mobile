GYM COACH — BEGINNER FITNESS PWA
================================

OVERVIEW
--------
Gym Coach is a static, mobile-oriented HTML/CSS/JavaScript progressive web app for learning basic movements, following a three-day full-body plan and keeping a local training log. It is not a medical device, certified personal trainer or validated form-scoring system.

BEGINNER PLAN
-------------
- Default schedule: Monday Workout A, Wednesday Workout B, Friday Workout C. Change the three days in Home; the app enforces a recovery day between scheduled sessions.
- Each workout has five movements, two sets by default, controlled repetitions and rests. Week 4 may offer a third set only after two recent top-of-range logs with 3+ reps in reserve and self-confirmed controlled technique and recovery.
- A session is planned for up to 45 minutes: 5-minute warm-up, 27–30 minutes of strength including rest and transitions, 7 minutes easy cardio and 3 minutes cool-down. Finish early rather than adding volume to fill time.
- The photographed bench and machine functions are not assumed. The app uses bodyweight squats and a prone W squeeze until staff confirms a stable support. Confirmed equipment is still subject to staff setup demonstrations and safe load selection.
- No calorie or protein goals, weight-loss promises, failure training or automatic weight increases are prescribed.

EQUIPMENT INVENTORY
-------------------
The inventory in My Gym Equipment is based on the supplied gym photographs. Dumbbells, treadmills, ellipticals and the upright cycle are identifiable. The seated cycle is probable. The padded bench, cable station operation and seated/plate-loaded machine functions need staff verification. Photo references are labels only; original photographs are not copied into the public repository.

CAMERA AND PRIVACY
------------------
- Camera permission is requested only after the user presses Start camera. Front/rear camera switching is available where the device supports it; changing away from the Form Coach screen stops the stream.
- MediaPipe Pose Landmarker runs locally in the browser. Approximate camera observations are available for side-view squat, wall sit knee bend and hold duration, wall push-up elbow movement, hip hinge, glute bridge and a front-view shoulder/hip level cue during a carry. Wall sits are an optional exercise, not part of the default workout plan. Optional spoken wall push-up phase cues do not grade form. Rows, bird dog and dead bug use written instruction only.
- Pose visibility is not a form grade. Camera estimates cannot verify machine setup, load, pain, balance, spinal safety or injury risk. Camera footage is not saved or uploaded by the app.
- MediaPipe JavaScript/WebAssembly files and the pose model are fetched from jsDelivr and Google-hosted model storage on first use. Those hosts receive normal asset requests.
- Schedule, set ticks, equipment confirmations and exercise logs are stored in local browser storage on the device. This storage is not encrypted and can be cleared by the browser. JSON export/import is available under Progress; exported files may contain training records and should be stored privately.

PWA AND GITHUB PAGES
--------------------
All app, manifest, icon and service-worker paths are relative so the project works from the GitHub Pages subdirectory:
https://pardhug.github.io/gym-coach-mobile/

The service worker caches the app shell, including app.js, and uses a network-first strategy for same-origin files with a cached offline fallback. The shell cache version is incremented when the app changes. The pose model is not cached; first-time camera coaching requires internet access. Camera access requires HTTPS.

Keep the current GitHub Pages source branch unchanged while this feature branch is under review. After the changes are merged into the configured deployment branch, verify the published HTTPS URL before treating the release as live.

HISTORY COMPATIBILITY
--------------------
The prior app stored set completion by array position. Existing ticks stay in local storage and are included in JSON export, but are not reassigned to the new stable exercise IDs because that could label old work incorrectly. New completion keys use date plus stable exercise ID and set number.

TECH AND LICENSES
-----------------
Plain HTML, CSS and JavaScript; MediaPipe Tasks Vision 1.2.3 Pose Landmarker Lite. See THIRD_PARTY_NOTICES.md for runtime and model license references. This repository has no project license granting general reuse rights.

PUBLIC SOURCE AND HISTORY
-------------------------
This is a static client-side app, so visitors can inspect code delivered to their browser even if the source repository is private. Earlier public commits in this repository contain personalized body-scan guidance. The current app is generalized, but this feature branch does not rewrite that history. Do not treat the existing public repository as a clean source release until repository visibility and historical data are handled. Previously created clones or forks cannot be recalled.

TEST LIMITS
-----------
Source-level checks should include JavaScript parsing, relative-path and manifest checks, service-worker cache checks, and a narrow-screen browser review. Live camera permission, device-specific camera switching, installation and offline behavior must be verified on an HTTPS deployment using the target Android/iOS devices; a local source preview cannot establish those production checks.

SAFETY
------
Start with bodyweight or very light resistance and several comfortable repetitions in reserve. Ask gym staff to demonstrate unfamiliar equipment and verify bench stability before use. Stop for pain, dizziness, chest discomfort or unusual breathlessness. Consult a qualified professional for individualized medical or nutrition advice.
