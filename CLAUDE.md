# 24/7 Voice Recorder website

One static page for the app's marketing site. No build step, no framework, no dependencies.

- `index.html`: all the text, styles (in `<style>`) and scripts (at the end of the file).
- The page is one screen: three lines, the store buttons and a looping app video. The lines light up in step with the
  video; `data-at` on each line is the second where its part starts, so change it when the video changes.
  On phones the video comes first and only the current line shows under it, sized so the logo row with
  its Get button stays in view. The logo sits next to the download buttons, and the video starts and ends on it.
- `assets/`: logo, `hero.mp4` (20 s loop, no sound), its cover, the still for people who turn motion off
  (`hero-text.webp`) and the headline font. The older `screen-*` and `features-*` files are not loaded by the page.
- The App Store and Google Play links are the `apple` and `android` constants in the script, and are repeated in the
  JSON-LD block and in `get/index.html`. Change all places together.
- `get/index.html`: the download link, https://247voicerecorder.com/get. Phones go straight to their store; computers go
  to the homepage. It only redirects, so it has no design of its own.

## Rules

- Pushing to `main` publishes to the live site, https://247voicerecorder.com. Pull before editing. Show the change locally and get a yes before pushing.
- Two people edit this. Never force-push or rewrite history; undo with `git revert`.
- Keep asset links relative (`assets/...`), so the page also works when opened locally.
- This repository is public. Never commit passwords, keys, customer data or private notes.
- Keep it one light page: compress new images to WebP and keep videos under about 5 MB.
- Check every change at phone width (about 390px) and desktop width.
- Only state app features and privacy claims that are true of the current app. Ask if unsure.
- Never delete or edit the `CNAME` file or change the Pages settings: that takes the live domain offline.
