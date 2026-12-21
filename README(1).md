# SM Sons Accounts – GitHub Pages + Firebase

Static app hosted on **GitHub Pages**; data lives in **Firebase Firestore**; users sign in with **Firebase Authentication** (email/password).

## 1. Firebase setup (5 min)
1. https://console.firebase.google.com → **Add project**.
2. **Build → Firestore Database → Create database** (production mode, pick a nearby region).
3. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable**.
4. **Authentication → Users → Add user**: create an account for each staff member. (No public sign-up exists in the app.)
5. **Firestore → Rules**: paste the contents of `firestore.rules` → **Publish**.
6. **Project settings (gear) → Your apps → Web (`</>`)** → register app → copy the `firebaseConfig` values into `firebase-config.js`.

## 2. GitHub setup
1. Create a new repository (use **Private** if you like; Pages on private repos needs a paid plan, otherwise use Public – your data is still protected by login + rules).
2. Upload `index.html`, `firebase-config.js`, `firestore.rules`, `README.md`.
3. **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
4. Open `https://<your-username>.github.io/<repo-name>/` and sign in.
5. **Authentication → Settings → Authorized domains**: add `<your-username>.github.io`.

## 3. Moving your existing data
Old data in a browser: open the app in that same browser after signing in and press **Import Existing Local Data**. Or use **Backup (JSON)** in the old file, then **Restore Backup** here.

## Notes
- Until `firebase-config.js` is filled in, the app runs in local (browser-only) mode.
- Every record stores which user added it.
- Keep downloading backups regularly.
