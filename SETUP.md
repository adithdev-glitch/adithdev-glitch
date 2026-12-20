# Upload guide (you can delete this file after setup)

1. Create a **public** repo named exactly `adithdev-glitch` (https://github.com/new). GitHub shows its README on your profile.
2. Upload `README.md` and the whole `assets/` folder (browser: Add file > Upload files), or:
```bash
git clone https://github.com/adithdev-glitch/adithdev-glitch.git
cd adithdev-glitch
# copy README.md and assets/ in here
git add . && git commit -m "Add anime profile" && git push origin main
```
3. Search the README for `REPLACE` and fix these placeholders:
   - Each project's repo link (`REPLACE_ME_<project>`) and live demo link (delete the demo link if there isn't one).
   - LinkedIn, Email and Portfolio buttons. The button cards say "add your ..." too; edit the sub-text in `assets/other-required-assets/contact-*.svg`.
4. Hard-refresh your profile (Ctrl/Cmd+Shift+R).

Notes: animations are SVG (SMIL) and work in current Chrome, Edge, Firefox and Safari. The stats cards come from public services (github-readme-stats, streak-stats, activity-graph, komarev) that sometimes rate-limit; delete a line if one stays broken. Palette: #0a0a1f night, #f472b6 sakura, #22d3ee cyan, #fbbf24 amber, #8b5cf6 violet.
