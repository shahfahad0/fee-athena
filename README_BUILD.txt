FeeApprovalApp - Final clean source package
===========================================

This package is the complete Android project root.

IMPORTANT:
- Do NOT upload Firebase Admin SDK / service-account JSON here.
- The Android Firebase file app/google-services.json is already included.
- Server push secret/service account stays on your portal server only.

Android Studio build:
1. Extract this ZIP.
2. Open the folder named FeeApprovalApp in Android Studio.
3. Wait for Gradle sync.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK path: app/build/outputs/apk/debug/app-debug.apk.
6. Rename to FeeApproval.apk if needed.

Codemagic build:
1. Upload the CONTENTS of FeeApprovalApp to the root of your GitHub repo.
2. Make sure the GitHub root contains: app/, build.gradle, settings.gradle, gradle.properties, codemagic.yaml.
3. In Codemagic, click Check for configuration files.
4. Run workflow: Build Fee Approval APK.
5. Download artifact: FeeApproval.apk.

This version includes:
- Login
- Pending approvals list
- Estimate detail
- Approve / Reject
- Firebase token registration attempt
- Auto-refresh every 20 seconds while app is open
- Local notification when a new pending approval appears while the app is running
