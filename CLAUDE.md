# 24/7 Voice Recorder website

One static page for the app's marketing site. No build step, no framework, no dependencies.

- `index.html`: all the text, styles (in `<style>`) and scripts (at the end of the file).
- `assets/`: logo, app screenshots (`screen-1..5.webp`), the feature video in two versions
  (`features-v2b-en_music.mp4`, `features-v2b-en_sfx.mp4`) and its cover. The sound button swaps between the two videos
  by building the file name in the script, so keep both names.
- The App Store and Google Play links are the `apple` and `android` constants in the script, and are repeated in the
  JSON-LD block. Change both places together.

## Rules

- Pushing to `main` publishes. Pull before editing. Show the change locally and get a yes before pushing.
- Two people edit this. Never force-push or rewrite history; undo with `git revert`.
- Keep asset links relative (`assets/...`), so the page works on the test address and on the real domain.
- This repository is public. Never commit passwords, keys, customer data or private notes.
- Keep it one light page: compress new images to WebP and keep videos under about 5 MB.
- Check every change at phone width (about 390px) and desktop width.
- Only state app features and privacy claims that are true of the current app. Ask if unsure.
- Do not add a `CNAME` file or change the Pages settings without the owner's go-ahead: that switches the live domain.
