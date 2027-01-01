# APEX FORMULA — phone-friendly APK build

This is a starter 3D racing game made with Three.js and packaged for Android using Capacitor. It includes a 3D circuit, rain, a formula-style car, garage car selection/paint choices, and touch driving controls.

## Build the APK from an Android phone using GitHub Actions

1. Create/sign in to a GitHub account in your phone browser.
2. Create a **public** repository named `apex-formula` (public avoids needing extra workflow permissions for a first-time setup).
3. Upload the contents of this ZIP to the repository root. Make sure `.github/workflows/build-apk.yml` is included. GitHub's mobile website may hide dot-folders; if so, use the browser's **Desktop site** option.
4. Open the repository's **Actions** tab. If prompted, enable workflows.
5. Select **Build APEX FORMULA APK** → **Run workflow**.
6. Wait for the workflow to finish with a green check.
7. Open the completed run, scroll to **Artifacts**, and download `apex-formula-debug-apk`.
8. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Tap it to install. Android may ask you to allow installs from that browser/file manager; only enable it for the app you used and turn it off again afterwards.

This workflow creates a **debug APK** for personal testing, not a Play Store release. It has not yet been compiled or tested on a physical phone. The 3D prototype is an early playable foundation, not a finished commercial racing simulator. A later pass is needed for better car models, opponents, audio, race rules, and performance tuning.
