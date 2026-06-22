# Aryze Email Signature Generator

A browser-based email-signature generator for the Aryze team with a **shared,
admin-managed asset library** (profile photos, logo, social icons, fixed texts)
backed by **Firebase Firestore** — no Cloud Storage, so it runs on the **free
Spark plan**.

- **Users** fill in their details, pick a profile photo from the shared library
  (or upload a one-off photo for their own signature), and copy a ready-to-paste
  signature (full + short).
- **Admins** log in and add/delete profile photos, change the logo, manage social
  icons, and edit the fixed texts (address, tagline). Changes are saved to
  Firestore and shared with everyone instantly.

Images are auto-resized in the browser (photos → 192px, logo → 68px, icons →
40px) and stored as compact base64 strings inside Firestore documents (well under
the 1 MB/document limit). This avoids Cloud Storage, which now requires the paid
Blaze plan.

The app runs in **demo mode** until you add a Firebase config: it still works as a
generator with the built-in seed assets, but uploads are local-only and admin is
disabled.

## Quick start (local)
Open `index.html` in a browser. Without a Firebase config it runs in demo mode.

## Enable the shared library + admin (Firebase, free Spark plan)

1. In the Firebase console open your project (**AutoSignatur**).
2. **Add app → Web (`</>`)**, register the app, and copy the `firebaseConfig`
   object.
3. In `index.html`, paste it into the `firebaseConfig` block near the top of the
   `<script>` (`apiKey`, `authDomain`, `projectId`, `storageBucket`,
   `messagingSenderId`, `appId`). `storageBucket` can stay even though we don't
   use Cloud Storage.
4. **Build → Authentication → Get started → enable Email/Password.**
5. **Create the admin user**: Authentication → Users → Add user. Use the admin
   email + password. The login form maps the username **Gry** to the email in
   `ADMIN_USERS` (default `gry@aryze.io`) — edit that mapping if you use a
   different email.
6. **Build → Firestore Database → Create database** (Production mode).
7. **Firestore rules** (Rules tab) — public read, admin-only write:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

8. **Authorized domains**: Authentication → Settings → Authorized domains → add
   your GitHub Pages domain (e.g. `<org>.github.io`) and `localhost` for testing.

> Cloud Storage is **not** used, so no Storage setup or Blaze upgrade is needed.

## Data model (Firestore)
- `photos/{id}` → `{ name, src (base64), order }`
- `icons/{id}` → `{ key, label, src (base64) }`
- `config/branding` → `{ logo (base64), address, tagline }`

## Deploy with GitHub Pages
1. Create a GitHub repo and push this folder.
2. Settings → Pages → Deploy from a branch → `main` / `/ (root)`.
3. Add the Pages domain to Firebase Authorized domains (step 8).

## Push this repo to GitHub
This folder is an initialised git repo:
```bash
git remote add origin https://github.com/<org-or-user>/<repo>.git
git push -u origin main
```

## Customising
All logic lives in `index.html`:
- `firebaseConfig` — your Firebase web config.
- `ADMIN_USERS` — username → auth-email mapping.
- `SEED` — built-in demo/fallback assets.

## Notes
- **Fonts in email:** mail clients don't load web fonts; recipients without Geist
  installed see Arial (declared as fallback). Expected for email signatures.
- **Images:** stored as base64 in Firestore and embedded into the copied
  signature. If a one-off local upload doesn't carry into Outlook desktop, select
  the rendered signature on the page and copy with Ctrl/Cmd+C.
- The company address/tagline are admin-managed and apply to everyone.

---
Internal Aryze tool. © Aryze. Not for external distribution.
