# Reaction Time Project Context

## Purpose

This is a static, accessible auditory reaction-time test. The app is implemented in `index.html` and has no build step or dependency installation.

## Current behavior

- Korean is the default interface language.
- Available languages: English, Korean, Vietnamese, Thai, and Traditional Chinese.
- Default sound choice is `Random / 랜덤`; Random selects a sound separately for each round.
- Available WAV sound categories:
  - `Pink Octo / 핑크 문어` — `pink octo.wav`
  - `Quiet Tray / 조용한 쟁반` — `quiet tray.wav`
  - `Chicken / 닭` — `chicken.wav`
  - `Tray 2 / 쟁반 2` — `tray2.wav`
  - `Tray 3 / 쟁반 3` — `tray3.wav`
- The pre-cue delay is randomized from 2 to 6 seconds.
- Default reaction mode is Shift on release. Users can choose press or release mode and select another key, including Ctrl/Control.
- The cue is auditory only. Do not add a visual change or text update at the moment the sound plays.
- Volume ranges from 0% to 200%, defaulting to 100%.
- Reaction times are grouped by the sound category that actually played.

## Audio files

Use the WAV files in the project root. Older MP3 and OGG files are in `legacy/` and are intentionally ignored by Git. Keep filenames with spaces URL-encoded when assigning them to the audio element in JavaScript.

## Deployment

- GitHub repository: https://github.com/267thao/reaction-time
- GitHub Pages site: https://267thao.github.io/reaction-time/
- Pages deploys from the `master` branch.
- Before pushing, check `git status`, commit the intended changes, and push to `origin master`.
- The small corner badge in `index.html` shows the current build version. Increment it for each release so the offline project and deployed site can be compared.

## Editing guidance

- Keep the app self-contained in `index.html` unless a change clearly needs another file.
- Preserve keyboard accessibility, screen-reader labels, and reduced-motion behavior.
- Preserve the no-visual-cue rule at the exact sound event.
- Do not remove or rename sound files without updating the sound selector and source mapping.
