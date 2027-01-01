# MyExpense public website — Day 1 prototype (actual app screenshots)

This is a static, responsive product website for the MyExpense Android expense tracker. The hero preview and screenshot gallery use screenshots supplied from the current Android app.

## Open locally

1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. For a local development server, run `py -m http.server 5500` from this folder and visit `http://localhost:5500`.

## Current prototype status

- Responsive homepage, feature descriptions, privacy positioning and download section are implemented.
- Actual Android app screenshots are included in `assets/screenshots/`.
- The APK download control is intentionally marked as not published. A verified signed release APK still needs to be built and tested.
- Some supplied screenshots show example transaction amounts and a note. Review and sanitize these screenshots before making the website public.

## Publish with GitHub Pages

1. Create a public GitHub repository, for example `myexpense-website`.
2. Upload the contents of this folder (not the parent folder) to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. The public URL will be shown in the Pages settings.

## Add the APK later

1. Build a signed Android release APK from the complete MAUI project.
2. Test installation and launch on a clean Android device.
3. Review app permissions and prepare a privacy notice before public distribution.
4. Create a GitHub Release and attach the verified `.apk` file.
5. Replace the disabled APK status in `index.html` with the exact GitHub Release download URL.

Do not publish a Debug APK or an unverified package as the public release.
