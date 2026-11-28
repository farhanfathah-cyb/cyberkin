# CyberKin Live Lab
Adult-only browser-based awareness simulator. iOS 27-inspired and Pixel-style Android interfaces are approximations, not OS emulators or exact replicas. Eight fictional missions (seven scam scenarios and one expected notification). No network requests, credentials, real calls, or external libraries. Scores reset on reload. English-only first edition. Version 1.2 adds two simulated voice calls with local synthetic English audio, looping ringtone, replay, mute, transcripts and end-call controls. No microphone or telephony. Browser autoplay policies may block the ringtone; use Replay ringtone. Audio is deliberately synthetic and not a real person or institution.

## Run
Open index.html locally or serve this folder with `python3 -m http.server 8000` and visit http://localhost:8000.

## Deploy
Upload all files to a separate GitHub repository or replace the existing CyberKin repository after backing it up. Cloudflare Pages: framework None, no build command, output directory `.`. The `_headers` file adds security headers on Pages. Link your portfolio to the deployed site.

## Extend
Edit the missions array in app.js. Each mission has one or more steps; a choice with null advances to the next step, true ends with safe feedback, false ends with risky feedback. All links in content must remain fictional and inert. Avoid real personal data, payment forms, and brand impersonation assets.

## Checks
Test each mission, both phone skins, safe/risky branches, home/restart, and small screen layouts before public launch. This is educational guidance, not a fraud detection service.
