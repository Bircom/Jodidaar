# READ ME FIRST — Jodidaar Website Development Handoff

**Start here at every cold start.** Update this file after every material website, hosting, content, or deployment change.

Last updated: **12 December 2026**

## 1. Current status at a glance

- **Authoritative local source:** `C:\Jodidaar.in`
- **Temporary public review site:** **https://ro.gogie.com/** — live on `pi55` for associates to review.
- **Local preview server:** **stopped intentionally** on 12 December. Port 8000 should not be running unless deliberately restarted.
- **Production website:** `https://jodidaar.in/` remains the older GitHub Pages site and has **not** been changed.
- **GitHub access:** currently unavailable; the matter is with GitHub. No commit, push, or GitHub Pages deployment has been performed from this rebuild.
- **Local Git state:** `C:\Jodidaar.in` currently has no `.git` metadata or configured remote. “Local website repo” means the local source folder, not an initialised Git repository.
- **Architecture:** static HTML/CSS, no JavaScript, framework, package manager, build step, backend, or external font dependency.
- The public `ro.gogie.com` files match the local `index.html`, `style.css`, and `assets` exactly. This Markdown handoff is local-only and was not deployed.

## 2. How to resume work

1. Read this entire file before editing or deploying.
2. Treat `C:\Jodidaar.in` as the current source. Do not restore an older backup unless explicitly asked.
3. Use **https://ro.gogie.com/** for the current public review version, not `jodidaar.in`.
4. Make and test changes locally first. To restart the preview:

   ```powershell
   python -m http.server 8000 --bind 127.0.0.1 --directory "C:\Jodidaar.in"
   ```

   Then open `http://127.0.0.1:8000/`. Stop only the Python `http.server` process when finished; do not delete the local website.

5. Run the browser checks described below before any deployment.
6. Keep this file current, especially review/deployment URLs, backups, content decisions, and remaining tasks.

## 3. Local files and supporting material

### Website source in `C:\Jodidaar.in`

- `00_READ_ME_FIRST.md` — this cold-start handoff; do not deploy publicly.
- `index.html` — complete single-page website content and metadata.
- `style.css` — full responsive design and accessibility rules.
- `assets/` — optimised images actually used by the page: `jodidaar-logo.webp`, `jodidaar-mark.webp`, `apple-touch-icon.png`, and three favicon PNGs.
- `Lighter_Logo.png` — original 1024px logo retained unchanged as the source image; the page uses smaller WebP derivatives.
- `Github_DNS_Settings.txt` — old DNS notes. The `www` target is still a placeholder and these notes are **not** authoritative deployment settings.

### Source reference

Working paper: `C:\Users\delhi\Downloads\Jodidaar_Youth_Foundation_Working_Paper_and_Brief-v9.pdf`

It is **not** publicly downloadable from the website. Do not publish it without the owner's approval.

### Backups and validation outside the source folder

- `C:\Jodidaar.in-backup-20261212-pre-redesign` — original local site before the rebuild.
- `C:\Jodidaar.in-validation` — validation script, reports, screenshots, transfer archive, and pre-Bircom-update HTML/CSS copies.
- `pre-bircom-update-index.html` and `pre-bircom-update-style.css` in that folder are the versions immediately before the expanded Bircom/contact update.

Do not treat validation screenshots or backup files as deployment source.

<!-- SECTION_4 -->
