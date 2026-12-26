# Cafeteria Al-Shareeda Android App

This project wraps your existing Cafeteria Manager HTML app in an Android WebView using Capacitor. Your supplied logo is included in the app header.

## Build your APK using GitHub

1. Create a new **public or private** repository on GitHub.
2. Extract this ZIP file on your computer.
3. Upload **all files and folders inside** this project folder to the repository (the `.github` folder is important).
4. Commit the files to the `main` branch.
5. Open the repository on GitHub and select **Actions**.
6. Open **Build Cafeteria Android APK** and wait for the workflow to finish.
7. Open the completed workflow run, scroll to **Artifacts**, and download `cafeteria-al-shareeda-apk`.
8. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Transfer it to your Android phone and install it. Android may ask you to allow installation from that source.

You can also run the workflow manually from **Actions → Build Cafeteria Android APK → Run workflow**.

## Important data note

- The app stores records locally on the device/browser storage. It does **not** automatically sync data between different phones or computers.
- Use the app's **Excel backup** or **JSON backup** regularly and keep copies somewhere safe.
- When reinstalling or clearing app storage, local records may be lost unless you have exported a backup.
- Test Excel/JSON export and restore on your target Android phone before relying on it for business records. Browser download behavior can vary inside Android WebView.

## Updating the app

Replace `www/index.html` with your updated HTML file (keep the filename `index.html`), commit and push. GitHub Actions will build a fresh APK.

## Notes

This workflow creates a **debug APK** for testing and direct installation. For Play Store publishing, you will need a signed release build and a secure signing key.
