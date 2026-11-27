# The Land of Mu — Listening Room

A static, mobile-friendly listening page hosted separately from the production repository.

## Features
- Select the Returning Light mastered candidate or original premaster
- Browser audio playback controls and direct WAV download
- Format, duration, SHA-256, and mastering measurements
- Links to production receipts, mastering report, and Music Ledger
- Listening review form with checklist, local browser save, and JSON export

## Publish with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main**, folder **/(root)**, and save.
4. Wait for Pages to publish; the URL is normally `https://vanellye.github.io/the-land-of-mu-listening/`.

## Review data
The form saves only in the visitor's own browser using localStorage. It does not send data to a server. The visitor can export a JSON review file and share it manually. No server-side review collection is configured.

## Audio source
The WAV files are served from the public production repository's raw GitHub URLs. If audio is moved, update the source URLs in `index.html`.

## Release status
The demo is a 5.64-second sine-oscillator pipeline proof, not a finished commercial recording. Rights clearance, creative/human mastering review, and human listening approval remain pending. This page does not imply release authorization.
