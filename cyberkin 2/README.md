# CyberKin — Safer Together

An independent, free cybersecurity awareness website for children, teens, adults and seniors. Version 1.0 is a static, dependency-free baseline for incremental development. All simulation messages are fictional and no real credentials or messages are requested.

## Run locally

Open Terminal in this directory and run `python3 -m http.server 8000`, then open http://localhost:8000. No npm installation or API key required.

## Publish to GitHub and Cloudflare Pages

1. Create a new empty GitHub repository named `cyberkin` (separate from your portfolio).
2. Upload the contents of this directory, including `_headers`, into the repository root and commit.
3. In Cloudflare Pages, connect the GitHub repository. Select no framework, leave build command empty, and set the output directory to `.` (repository root).
4. Deploy and test the generated `pages.dev` URL. Optionally add `cyberkin.farhanfathah.com` as a custom domain in the Pages project. Add a link to that URL in your portfolio after deployment.

## Files
- `index.html`: page structure and accessibility landmarks
- `style.css`: responsive interface
- `data.js`: translations, age groups, scenarios and emergency guidance
- `app.js`: interaction, progress and language selection
- `_headers`: Cloudflare Pages security headers

## Privacy and security
No accounts, analytics, external scripts, API calls, personal information fields or live scam links. Browser localStorage retains only completed scenario IDs and language preference; reset clears progress. DOM textContent is used for scenario rendering. The Pages headers restrict scripts to this origin and disable camera, microphone and location. Hosting providers may still process ordinary request logs. A quiz score measures practice completion only.

## Manual acceptance checks
- Select each age group and confirm the relevant activities appear.
- Choose a wrong answer and a correct answer; only correct answers increase completion, and repeated correct answers do not add extra credit.
- Reload and verify progress persists; reset and verify it clears.
- Switch English/Hindi/Malayalam and check text layout and translations.
- Complete the four family mission activities.
- Test keyboard navigation, screen reader feedback, and mobile widths.
- Review emergency links and guidance before public launch. Check response headers on the deployed site.

## Limitations and roadmap
Nine scenario-based activities, not full chat or voice simulations. Family mission uses the same local completion records as individual learning. No AI, voice, account synchronization, certificates or real scam detection yet. Hindi and Malayalam are draft translations needing human review. Emergency guidance is general and should be checked against current official resources before public release. Browser/device acceptance testing and accessibility audit remain to be done. The project is not affiliated with any bank, government agency or messaging service.

Next: expand WhatsApp into a branching conversation, then build simulated calls, add varied question difficulty, and improve accessibility. Consider AI only with a dedicated privacy and abuse-prevention design.
