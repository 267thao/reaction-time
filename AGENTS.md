# Reaction Time Project Context

## Purpose

This is a static, accessible auditory reaction-time test. The app is implemented in `index.html` and has no build step or dependency installation.

## Current behavior

- Korean is the default interface language.
- Available languages: English, Korean, Vietnamese, Thai, and Traditional Chinese.
- Default sound choice is `Random / 랜덤`; it uses the bag randomizer with two copies of every registered sound. `True random / 완전 랜덤` is the independent picker.
- Available WAV sound categories:
  - `Pink Octo / 핑크 문어` — `pink octo.wav`
  - `Quiet Tray / 조용한 쟁반` — `quiet tray.wav`
  - `Chicken / 닭` — `chicken.wav`
  - `Tray 2 / 쟁반 2` — `tray2.wav`
  - `Tray 3 / 쟁반 3` — `tray3.wav`
- The pre-cue delay is randomized from 2 to 6 seconds.
- Default reaction mode is Shift on Easy mode (press and hold to start, release after the cue). Hard mode starts with the button and rejects any key press before the cue. Users can select another key, including Ctrl/Control.
- The cue is auditory only. Do not add a visual change or text update at the moment the sound plays.
- Volume ranges from 0% to 200%, defaulting to 100%.
- Reaction times are grouped by the sound category that actually played.

## Audio files

Use the WAV files in the project root. Older MP3 and OGG files are in `legacy/` and are intentionally ignored by Git. Keep filenames with spaces URL-encoded when assigning them to the audio element in JavaScript.

## Sound registry and bag randomizer

The sound registry is currently the `sounds` array inside `chooseSound()` in `index.html`:

```js
const sounds = ['pink', 'quiet', 'chicken', 'tray2', 'tray3'];
```

Random mode builds its bag with `[...sounds, ...sounds]`, so every registered sound receives exactly two entries per bag. When adding a sound:

1. Add its ID once to the `sounds` array.
2. Add a matching option to the `sound` selector with translations.
3. Add its filename mapping in `updateSound()`.
4. Add its display-name translations in `soundName()` / `uiTranslations`.
5. Add its ID to the category list in `showHistory()`.
6. Add the WAV file to the project root and keep the filename URL-encoded when needed.

Do not manually duplicate individual sounds in the bag. The spread expression must remain the source of the two-copy behavior.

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
