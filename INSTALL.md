# Safe installation — Linux Mint / GitHub Pages
1. Keep nxw-original-backup.zip offline. It is a snapshot, not full Git history.
2. Open https://github.com/jgcampbell300/nxw/settings/pages and record the current source branch, folder and deployment method. This package assumes branch publishing from /(root). If different, stop and adapt before publishing.
3. In Terminal: `git clone https://github.com/jgcampbell300/nxw.git` then `cd nxw`. Authenticate with GitHub if required. Ensure `git status` is clean.
4. Assuming main is the publishing branch: `git switch main` then `git pull --ff-only` then `git branch backup-original` then `git push origin backup-original`. If branch exists, choose a unique backup name; never overwrite it.
5. `git switch -c nexus-redesign` (choose a unique name if needed).
6. Extract nexus-website.zip to a separate directory. Copy its contents, including hidden .nojekyll, into the cloned nxw directory, NOT into a nested nxw directory. Do not remove .git. Example: `cp -a ~/Downloads/nexus-website/. .` (adjust source to actual extraction folder). No wholesale deletion is needed. Review `git status` and `git diff` for unexpected changes; do not overwrite newer work blindly.
7. Run `python3 -m http.server 8000` in the clone and open http://localhost:8000/ . Test navigation, forms and demos. Ctrl+C stops server.
8. `git add -A` then `git diff --cached --stat` then `git commit -m "Redesign Nexus public website"` then `git push -u origin nexus-redesign`.
9. On GitHub Settings > Pages, if using Deploy from a branch, select nexus-redesign and /(root), then Save. Wait for deployment and check https://jgcampbell300.github.io/nxw/ . If using Actions, do not switch blindly; review workflow instead.
10. Keep main and backup-original unchanged until satisfied. See RECOVERY.md.

Public hosting warning: all published files may be accessible. Never include secrets or private data. Original prototype files are preserved; review them before publishing. Forms only download local JSON drafts.
