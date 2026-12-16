# 뼈 해부학 땡시 (Bone anatomy ttaengsi quiz)

Static site — no build step. `index.html` + `data.json` + `img/`.
Study / Exam modes, question Bank, wrong-answer Bank, hard structures, and optional **Google Drive sync** of your progress.

## 1. Host on GitHub Pages

1. Create a repository and upload everything in this folder (keep `.nojekyll`, `config.js`, `data.json`, `img/`).
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.**
3. After about a minute the site is at `https://<your-username>.github.io/<repo-name>/`.

Without step 2 below the quiz works fully; progress is just stored in each browser (use the backup/restore box to move it).

## 2. Turn on Google Drive sync (one-time, about 5 minutes)

Progress (wrong answers, hard structures, excluded questions) is stored in a hidden app-data file in *your* Google Drive
(`drive.appdata` scope — it never appears in your normal Drive and the app cannot read any other file).

1. Go to <https://console.cloud.google.com/> → create a project (any name).
2. **APIs & Services → Library →** enable **Google Drive API**.
3. **APIs & Services → OAuth consent screen** (or *Google Auth Platform*): User type **External**, fill app name + your email.
   Scopes: `openid`, `email`, `profile`, and `.../auth/drive.appdata` (all non-sensitive, no Google verification needed).
   Click **Publish app** (status "In production"). If you leave it in *Testing*, add your Google accounts as test users and sign-in expires every 7 days.
4. **Credentials → Create credentials → OAuth client ID → Web application.**
   **Authorized JavaScript origins** (origin only — no path, no trailing slash):
   - `https://<your-username>.github.io`
   - `http://localhost:8000` (optional, for testing locally)

   Leave redirect URIs empty. Copy the Client ID (`1234-abcd.apps.googleusercontent.com`).
5. Open `config.js`, paste it into `GOOGLE_CLIENT_ID`, commit. (A Client ID is not a secret.)
   Alternatively paste it at runtime in the **☁ Drive** panel; that is stored only in that browser.
6. Open the site → **☁ Drive → Google로 로그인**. Do the same on your other devices.

### How syncing behaves
- Offline-first: the quiz always works from the browser's own storage; sync runs 4 s after a change, when the tab is hidden/shown, when you come back online, and every 5 min.
- If only one side changed since the last sync, that side wins (so clearing the wrong-answer bank propagates).
- If both devices changed, the records are merged (newest wrong answer, union of hard/excluded, highest miss count) — a deletion made on one device can come back in that case.
- Signing in with a different Google account asks before discarding this browser's local records.
- Google sign-in only works from `https://` origins you listed (or `localhost`), not from a `file://` copy.

## 3. Local test

```
python3 -m http.server 8000     # then open http://localhost:8000
```

## Updating questions
`data.json` holds the cards: `{id, img, w, h, sec, src, marks:[{x, y, a, acc[], ko, cl, g}]}` (x, y are 0–1 positions of the numbered marker; `acc` are accepted spellings).

## Note on images
The figures are derived from your course material (lecture PDFs/videos and atlas figures). A public GitHub Pages repo makes them public —
check your course/copyright rules, or keep the repo private (Pages from private repos needs a paid GitHub plan).
