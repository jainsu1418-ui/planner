# StudyRush — Student Routine Planner (GitHub to Android APK)

Is folder ko aap seedha apne GitHub repository me push karke bina Android Studio ke **Android `.apk`** build kar sakte hain.

## APK Kaise Banayein (4 Simple Steps)
1. GitHub par ek naya repository banayein (e.g., `studyrush-app`).
2. Is ZIP ke andar ki saari files (including `.github/workflows/build-apk.yml`) us repo me upload/push karein.
3. GitHub repo ke **Actions** tab me jayein — **"Build Android APK"** workflow automatically run hoga (2–3 minute lagte hain).
4. Workflow complete hone par neeche **Artifacts** section se **`StudyRush-Debug-APK`** download karein, unzip karein, aur `app-debug.apk` apne Android phone me install karein!
