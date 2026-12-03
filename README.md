# INSIGHT CBT — Personal PWA MVP

## Included in this first prototype
- Responsive iPhone-first PWA interface
- Home dashboard and daily mood/stress check-in
- Guided self-analysis worksheet
- CBT thought record worksheet
- AI companion demo flow (not connected to a real model yet)
- Growth map based on locally stored entries
- JSON export and local data deletion
- Basic offline caching via service worker

## Important limitations
- Entries are stored in the current browser's localStorage. Clearing browser data can remove them.
- No account, cloud sync, encryption-at-rest, or multi-user separation is implemented yet.
- AI screens are clearly marked as guided/demo mode. No API key is included and no real AI request is made.
- Do not use this prototype for diagnosis, crisis support, or as a substitute for professional care.

## GitHub Pages deployment
1. Extract this folder.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, and the `icons` folder to the repository root.
3. In GitHub, open **Settings → Pages**.
4. If the Pages source selector is unavailable, first check repository visibility, permissions, and whether Pages is supported/enabled for the repository/account. For a branch-based deployment, choose **Deploy from a branch**, then `main` and `/(root)`.
5. Open the published HTTPS URL on iPhone Safari, tap Share → Add to Home Screen.

## Next engineering milestones
1. Add a secure backend (e.g. Supabase Edge Functions) for AI requests. Never put an API key in browser JavaScript.
2. Add authentication and per-user data isolation before public release.
3. Add privacy controls, retention/deletion policies, consent screens, rate limits, and safety escalation guidance.
4. Validate CBT content and AI behavior with qualified clinical reviewers before making therapeutic claims.
