STUDENT HUB — PHONE-FIRST PWA

An independent mobile-first Progressive Web App (PWA) for LUANAR students
(Bunda and City campuses).

Configured Academic Platforms:
- SARIS Portal: https://share.google/muV8BzXHmkTFmuYTq
- Moodle: https://elearn.luanar.ac.mw/

Included Features:
- Email & password account login/sign-up stored locally on the user's device
- Personal student profile with automatic academic year progression each August
- Two-community membership (programme-specific room + General LUANAR Community)
- On-device live community chat with multi-tab realtime sync
- In-app portal & Moodle viewer with external browser fallback
- Free built-in AI Academic Assistant (no separate AI sign-in required)
- Offline-ready PWA manifest, updated service worker (sw.js), and app icon

DATA & PRIVACY:
- Accounts, profiles, AI history, and community messages are stored locally
  on the user's device using localStorage (no shared backend server yet).
- Logging out ends the active session while keeping the user's saved data
  on the device until they log back in.
- This is an independent student project, not an official LUANAR application.

HOSTING & INSTALL:
1. Upload index.html, sw.js, manifest.webmanifest, and icon.svg to a static
   HTTPS host (GitHub Pages, Netlify, Vercel, Cloudflare Pages, etc.).
2. Open the HTTPS URL in Chrome (Android) or Safari (iOS) and choose
   "Install app" or "Add to Home screen".

PWABUILDER / ANDROID PACKAGING NOTE:
- PWABuilder requires a public HTTPS PWA.
- If packaging for Google Play via PWABuilder, consider also exporting 192x192
  and 512x512 PNG versions of icon.svg and adding them to manifest.webmanifest.
