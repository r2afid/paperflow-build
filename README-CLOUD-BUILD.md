# PaperFlow cloud APK build pack

This pack lets GitHub Actions compile the PaperFlow Android + Rust project in the cloud.
You can do the setup from a phone browser; you do not need Android Studio locally.

## Phone-only setup

1. Sign in to GitHub in your browser and create a **new empty repository** (for example `paperflow-build`). Do not add a README or license.
2. Open the new repository and choose **Add file → Upload files**.
3. Upload these two items from this pack:
   - `PaperFlow-Android-Rust-Source.zip`
   - `.github/workflows/build-apk.yml`

   Important: GitHub's web uploader may not preserve the hidden `.github` folder if you upload a folder. If needed, create `.github/workflows` in the repository using **Add file → Create new file**, name the file `.github/workflows/build-apk.yml`, and paste the contents from this pack's workflow file.
4. Commit the files to the `main` branch.
5. In the repository, open **Actions → Build PaperFlow APK → Run workflow**. If it already ran after the commit, you can open that run instead.
6. Wait for the job to finish. A green check means the build completed.
7. Open the completed workflow run, scroll to **Artifacts**, and download `PaperFlow-debug-apk`.
8. Extract the downloaded artifact ZIP on your phone. Install `app-debug.apk`. Android may ask you to allow installs from your browser or file manager.

## Notes
- The APK is a debug build, not a Play Store release. Android may show the usual “not from Play” installation prompt.
- This workflow builds the source as provided. It does not guarantee the app has been tested on your particular phone.
- If the workflow fails, open the failed job and share the first red error section; that is usually enough to diagnose the build issue.
- GitHub Actions usage limits depend on your GitHub account and repository settings.
