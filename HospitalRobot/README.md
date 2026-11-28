# Hospital Robot – Android app (APK)

The app itself is `app/src/main/assets/index.html`. To change the app, edit that file and rebuild.
The Android part (`MainActivity.java`) just shows the page full screen.

## Get the APK from GitHub (no Android Studio needed)
1. Put this folder in a GitHub repository and push it.
2. Open the repository on GitHub → **Actions** → **Build APK**. It runs on every push (about 3–5 minutes).
3. Open the finished run → **Artifacts** → download **HospitalRobot-apk** (a zip with `app-debug.apk`).
4. Copy `app-debug.apk` to the phone and open it. Android will ask to allow installing from this source → allow.

## Build with Android Studio
Open this folder in Android Studio → let Gradle sync → **Build → Build APK(s)**.
The APK is in `app/build/outputs/apk/debug/`.

## Notes
- Works on Android 8.0 and newer.
- This is a debug build (fine for testing on team phones). For a store/release build, create a signing key and run `assembleRelease`.
- Accounts and history are saved on the phone only until the FastAPI backend is connected (see the `BACKEND` comments in index.html).
- The page can call an `http://` backend on the hospital network during development (mixed content is allowed in `MainActivity.java`). Use https in production.
