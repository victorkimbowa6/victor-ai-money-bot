VICTOR AI MONEY BOT — FREE STARTER PROJECT

WHAT THIS VERSION DOES
- Mobile-friendly website that can be installed as a PWA on Android.
- Graphics service page with WhatsApp contact link and customer lead capture.
- Affiliate link manager.
- Freelance job/application tracker with links to established platforms.
- Built-in rule-based business helper (not a live AI model).
- Income and expense tracker in UGX, CSV export and JSON backup.
- Saves data in the browser on the device.

IMPORTANT LIMITATIONS
- No income is guaranteed. This is a business management starter, not a money-generating machine.
- No automated job scraping, job applications, affiliate signup or purchasing.
- No live AI API connection. A real AI connection needs a secure backend and an API provider.
- WhatsApp link opens a chat. Fully automated WhatsApp messaging requires an approved WhatsApp Business Platform setup.
- No online payment processing or automatic withdrawals.
- Data is stored locally in the browser. Clearing browser data or changing phones can remove it; use the backup button.

HOW TO RUN ON ANDROID
OPTION A — GITHUB PAGES (free static hosting)
1. Extract this ZIP.
2. Create/sign in to GitHub.
3. Create a new PUBLIC repository, e.g. victor-ai-money-bot.
4. Upload index.html, styles.css, app.js, manifest.json, sw.js and README.txt to the repository root (not inside another folder).
5. Open repository Settings > Pages.
6. Under Build and deployment choose Deploy from a branch.
7. Select main and /(root), then Save.
8. Wait for GitHub Pages to publish. Open the website URL GitHub provides.
9. In Chrome on Android, open the URL, tap the three-dot menu, then Install app or Add to Home screen.

OPTION B — TEST LOCALLY
Open index.html in a browser. Some browsers restrict PWA install and offline mode on local files; use GitHub Pages for the installable version.

CUSTOMIZE
- Open index.html and app.js in Acode to edit the content.
- Default business WhatsApp and email are prefilled. Change them in Settings inside the app.
- Use your own approved affiliate URLs; never invent referral links.
- Job links are public platform home/search pages; create your own accounts and check eligibility/payment rules.

NEXT SECURITY/PRODUCTION STEPS
Before collecting sensitive customer information or adding real AI/payment features, add a secure backend, authentication, database, privacy notice, backups and server-side API key storage. Do not put secret API keys in app.js.
