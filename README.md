# LivingSeed Meetings (Phase 1 + 2: users, roles, centers, meetings, import)

```
Phone / laptop (GitHub Pages app) --JSON--> Apps Script API --> Google Sheet "LivingSeed Meetings"
```

## Files
| File | What it is |
|---|---|
| `Code.gs` | The API. Goes into Apps Script inside the "LivingSeed Meetings" spreadsheet. |
| `index.html` | The app screens (logo is built in). Goes on GitHub Pages. |
| `config.js` | The only setting: the Apps Script web app URL. Goes on GitHub Pages. |
| `manifest.webmanifest` | Lets the app install on a phone's home screen. |
| `icons/` | Home-screen and browser icons. |
| `img/logo.webp` | The LivingSeed logo (also kept inside `index.html`). |

## A. The spreadsheet and the script
1. Create a new Google Sheet named **LivingSeed Meetings**.
2. **Extensions > Apps Script**. Delete the starter code and paste all of `Code.gs`.
3. At the top, change `FIRST_USER` to your name, your phone number and a starting PIN. Save.
4. Choose **setup** in the function list, press **Run**, and allow access. The tabs, roles and first user are created.
5. **Deploy > New deployment > Web app.** Execute as: **Me**. Who has access: **Anyone**. Deploy and copy the **Web app URL** (ends with `/exec`).
6. After any later change to `Code.gs`: **Deploy > Manage deployments > pencil > Version: New version > Deploy**. The URL stays the same.

## B. The app on GitHub Pages
1. On GitHub, create a **public** repository, for example `livingseed-meetings`.
2. **Add file > Upload files** and drag in everything from this folder: `index.html`, `config.js`, `manifest.webmanifest`, and the `icons` and `img` folders. Commit.
3. Open `config.js` on GitHub, click the pencil, paste your `/exec` URL between the quotes, and commit.
4. **Settings > Pages > Source: Deploy from a branch > main, folder /(root) > Save.** After a minute your link appears.
5. Open the link. Sign in with the phone and PIN you put in `FIRST_USER`. You are asked to set your own PIN.

## C. Install on a phone
- Android (Chrome): menu > **Install app** or **Add to Home screen**.
- iPhone (Safari): Share > **Add to Home Screen**.

## First steps in the app
1. **Centers**: add your centers. 2. **Users**: add your Admins and Center Leaders (a temporary PIN is shown once). 3. **Meetings**: create a meeting, tick its centers, and open it. 4. **Import**: bring in old MLR and SAYCO sheets (share each one with the account that owns the spreadsheet).
