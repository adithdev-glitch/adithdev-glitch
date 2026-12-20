# Upload guide (delete this file after setup if you like)

## 1. Create the special repository
GitHub shows a repo's README on your profile only when the repo name matches your username.
1. Go to https://github.com/new
2. Owner: `adithdev-glitch`, name: `adithdev-glitch`
3. Set it to **Public**. Don't tick "Add a README" if you plan to push from the command line.

## 2. Upload
**Option A, browser:** open the new repo, choose *Add file > Upload files*, drag in `README.md` and the whole `assets` folder, then commit to `main`.

**Option B, command line:**
```bash
git clone https://github.com/adithdev-glitch/adithdev-glitch.git
cd adithdev-glitch
# copy README.md and the assets/ folder into this directory
git add .
git commit -m "Add Bleach-themed profile"
git push origin main
```

## 3. Replace the placeholders (search the README for `REPLACE`)
| Placeholder | Replace with |
|---|---|
| `REPLACE_ME_<project>` in each repository link | The real repository name, e.g. `https://github.com/adithdev-glitch/your-repo` |
| `REPLACE-ME-LIVE-DEMO-<project>.example` | The deployed URL. If a project has no demo, delete the "Live demo" link |
| LinkedIn and Email in the footer | Your real LinkedIn URL and email |

I couldn't read your repositories from my environment, so no repository URL, demo link or feature has been guessed.

## 4. Check
- Hard-refresh your profile page (Ctrl/Cmd+Shift+R).
- Animations are SVG (SMIL). They play in current Chrome, Edge, Firefox and Safari.
- The stats cards use public community services (github-readme-stats, streak-stats, activity-graph, trophies, komarev). They occasionally rate-limit and show an error image for a while. If one stays broken, remove that line from the README.
- Stats only count activity visible on your profile. Turn on *Private contributions* in your profile settings to include private work.
- The Japanese text uses your device's installed fonts, so it appears on any normal system.

## Editing the artwork
Every asset in `assets/` is plain SVG, so you can edit text and colours in any editor. The palette is `#07060d` black, `#f2f0f7` white, `#8b5cf6` purple, `#e11d48` crimson, `#38bdf8` blue.
