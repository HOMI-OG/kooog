BUILD YOUR GYM LOG APK (free, no Android Studio needed)

1. Make a free account at github.com and create a new repository (any name, set it to Private).
2. Upload everything from this folder to the repository, including the hidden .github folder
   (easiest from a laptop: unzip, then drag the files and the .github folder into the GitHub upload page).
3. Open the repository > Actions tab > "Build APK" > Run workflow. Wait about 5-8 minutes.
4. Open the finished run > Artifacts > download "gym-log-apk" (a zip) > unzip it to get app-debug.apk.
5. Send app-debug.apk to your phone, tap it, and allow "Install unknown apps" when asked.

Notes:
- This is a debug APK for personal use. Android may show a warning; that is normal for apps outside the Play Store.
- Your logs are saved inside the app on your phone. Use the Backup button on the Body weight tab now and then.
- Not tested by me end to end, so if the build fails, open the failed run and send me the error text.
