# CEH Quest: website edition

One folder, no build step. Host it free on GitHub Pages and use it on laptop and phone with the same progress.

## 1. Put it online (about 5 minutes)

1. On github.com click **+ → New repository**. Name it `cehquest`, choose **Public**, click **Create repository**.
2. Click **uploading an existing file**. Drag in **everything from this folder** (index.html, sw.js, manifest.webmanifest, the four icon PNGs, .nojekyll). They must sit at the top level of the repo, not inside a sub-folder. Click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* set **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**, click **Save**.
4. Wait 1 to 2 minutes. Your site is at `https://YOUR-USERNAME.github.io/cehquest/`

A free GitHub account needs a public repo for Pages, so anyone with the address can read the lessons. Your progress is **not** in the repo: it goes to a private file in your own GitHub account (step 2).

## 2. Same progress on laptop and phone

On your laptop, open the site and go to **Me → Connect GitHub sync**.

1. Tap the link in the pop-up. It opens a GitHub token form with only the **gist** permission ticked.
2. Set Expiration to "No expiration" (or a date after your exam), click **Generate token**, copy it.
3. Paste it into the site and tap **Connect**.

Then **Me → Link another device → Copy link**, send that link to your phone (WhatsApp or Telegram to yourself) and open it there. The phone connects itself and shows the same progress. The link contains your token, so do not share it.

How it behaves:
- Progress is saved to a private gist called `cehquest-progress.json` a few seconds after you study, when you leave the page, and every 90 seconds while it is open. It is pulled whenever you open the site again.
- Work done offline on both devices is merged, never overwritten. Settings that suit one screen (theme, text size, voice, animations) stay on each device.
- GitHub keeps every version of the gist. To roll back, open the gist and use its **Revisions** tab.
- The token is stored only in your browser and can only touch your gists. To revoke it, delete it at github.com/settings/tokens.

## 3. Bring your old progress over

In the old app (claude.ai link): **Me → Export progress code → Copy**. In the new site: **Me → Import progress code → paste**. It then syncs to your other devices.

## 4. Install it like an app

- Android or desktop Chrome: ⋮ menu → **Install app** (or **Me → Install app**).
- iPhone: Share → **Add to Home Screen**.

After the first visit the site also opens with no internet.

## 5. Optional: AI Maya

Without a key, Maya answers from your guide and the "Explain it differently" button is hidden. If you have an Anthropic API key, paste it in **Me → AI Maya**. It stays in this browser only and is never synced. Voice reading and talking use your browser's speech features (best in Chrome or Edge).

## 6. Short on time? Use the Sprint plan

Home → **Sprint plan** → choose days (for example 3), focused hours a day, start time. It schedules every lesson, boss fight, revision sheet and drill hour by hour, adds breaks, and puts a full mock exam on the last day. If it does not fit, **Auto-fit** skims modules (lessons swapped for the revision sheet + boss fight). Lessons and boss fights tick themselves off. **Rebuild plan** re-plans only what is left. **Add to calendar** exports the whole plan.

## 7. Laptop shortcuts (press ? in the app)

Right arrow / Space / Enter: next. Left arrow: back. A B C D (or 1 to 4): answer. Space flips a flashcard, right arrow = got it, left arrow = again. F flags an exam question, G opens the navigator. R reads aloud, M talks to Maya. / or Ctrl+K searches. 1 to 5 switch screens. Esc closes or goes back.

## Updating later

Upload the new `index.html` and `sw.js` over the old ones (same names replace the old files) and commit. Your devices show "New version ready. Tap to update".
