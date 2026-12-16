# Peopletrail RFP Engine

Upload every file in this folder to the root of a GitHub repository and turn on GitHub Pages (Settings → Pages → Deploy from branch → main / root).

## Shared database (Firebase project `rfp-engine-31aa5`)
The site opens with a sign-in screen. Only People Trail Google accounts (@peopletrail.com) can open the pipeline, and every change, deletion, export and sign-in is written to an audit log (Rules → Audit log → Export for audit).

One-time setup in the Firebase console (console.firebase.google.com → rfp-engine-31aa5):
1. **Build → Firestore Database → Create database.** Production mode, location `nam5 (United States)`.
2. **Firestore Database → Rules:** delete what's there, paste the contents of `firestore.rules`, click **Publish**.
3. **Build → Authentication → Get started → Sign-in method → Google → Enable** (support email: yours) → Save.
4. **Authentication → Settings → Authorized domains → Add domain:** your GitHub Pages address, e.g. `yourname.github.io` (no https://, no folder).

If your team's emails don't end in @peopletrail.com, change that one line in `firestore.rules` and publish again.

The first person to sign in on a browser that has data saved from before sees **Move them to the shared database**. After the move, that browser no longer keeps its own copy.

## Add to the home screen
- **iPhone / iPad (Safari):** open the site → Share → **Add to Home Screen**.
- **Samsung / Android (Chrome or Samsung Internet):** open the site → menu (⋮ or ≡) → **Install app** or **Add to Home screen**.

## Notes
- Claude drafting and HubSpot sync run in the Claude-hosted version. Both versions keep an audit log, but the two databases are separate; use Rules → Download backup / Restore backup to move data between them.
- After you upload a new index.html, reopen the app once online to get the update.
