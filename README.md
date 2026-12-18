# Daybloom 🌸
Habits · Tasks · Money, private and on your phone. No accounts, no servers, no subscriptions.

## Put it on your phone (one time, ~5 minutes)
1. Make a free GitHub account → create a new **public** repository called `daybloom`.
2. "Add file → Upload files" → drag in everything from this folder (index.html, manifest.webmanifest, sw.js, and the icons folder). Commit.
3. Settings → Pages → Source: "Deploy from a branch" → Branch: main, folder / (root) → Save.
4. After a minute your app is at `https://YOUR-USERNAME.github.io/daybloom/`.
5. Open that link in **Chrome** on your phone → ⋮ menu → **Add to Home screen → Install**.

Only the app's code is on GitHub. Your habits, tasks and spends are saved only on your phone.

## Updating the app later
Upload the changed files to the same repository. The installed app picks them up the next time you open it twice.
Your data is not affected by updates. In `sw.js`, bump `daybloom-v1` → `daybloom-v2` when you change files.

## Keep your data safe
Settings → Backup → "Share / save to Drive" every couple of weeks (the app reminds you).
Uninstalling the app or clearing Chrome's site data erases it. Restore with "Restore from a backup file".
