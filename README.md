# Skew Me Once

A daily, four-round media-literacy web game. Studio Edition 4.0.

## Play locally

Open `index.html` in a modern browser. Images, styles and game logic are embedded in the file. Google Fonts load when network access is available; system fonts provide fallbacks. No install or build command is required.

The rounds cover loaded-word highlighting, headline-to-outlet tracing, synthetic image selection, and editorial headline writing. Progress is saved in browser local storage for each America/Chicago calendar date. Challenge links encode the player’s headline and work across devices when hosted at a public URL.

## Upload to GitHub

1. Create a repository named `skew-me-once` under your account. Choose the visibility you prefer.
2. Extract this ZIP, open the `skew-me-once` folder and upload its contents to the repository root. Upload `index.html` and the supporting files, not the ZIP itself or a nested enclosing folder.
3. Commit the uploaded files.

## Optional: make the game playable with GitHub Pages

For a repository eligible for GitHub Pages, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select your default branch and **/(root)**, then save. GitHub will display the published game URL after deployment. Enabling Pages publishes the game publicly; decide whether that is what you want before enabling it.

## Notes

- Round 2 uses archived January 17, 2025 TikTok headlines from Reuters, Fox News, MSNBC and Vox; links are included in the game. The wording is archival, not current legal guidance.
- The image round contains three documented camera photographs and six generated scenes. Its answer key uses known origins rather than a visual AI detector.
- Clippings and editorial scoring are game models. Some content and daily shuffling are selected from a bundled set; this version does not fetch a new live news feed each day.
- Gameplay logic checks passed during development. Full visual browser verification was unavailable in the build environment.

See `CREDITS.md` for image attribution and supplied-reference details.
