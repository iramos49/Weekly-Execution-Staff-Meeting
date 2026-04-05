# Weekly Execution Staff Meeting — Cartridge & Devices (static site)

This folder is already in **GitHub Pages** shape: `index.html` at the repo root, images beside it, and a `.nojekyll` file so GitHub does not run Jekyll over your HTML.

## Your shareable link (after you publish)

Anyone can open this in a browser or in Slack:

**`https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO_NAME/`**

Example: if your username is `janesmith` and the repo is `staff-meeting-site`, the link is  
`https://janesmith.github.io/staff-meeting-site/`

Use a **public** repository if the whole team should open it without logging in.

## Publish once (about 3 minutes)

1. On [github.com/new](https://github.com/new), create a repository (any name, e.g. `weekly-staff-meeting`). Do **not** add a README or `.gitignore` on GitHub (you already have files locally).

2. In Terminal, from **this folder**:

   ```bash
   cd "/Users/iramos/Desktop/Cursor "
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

   Replace `YOUR_GITHUB_USERNAME` and `YOUR_REPO_NAME` with yours. If you already added `origin`, use `git remote set-url origin https://github.com/...` instead.

3. On GitHub: open the repo → **Settings** → **Pages** → under **Build and deployment**, set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**.

4. Wait about **1–2 minutes**, then open your `https://USERNAME.github.io/REPO/` URL. Paste that same URL into **Slack**; it works like any normal website link.

### Optional: GitHub CLI

If you use [`gh`](https://cli.github.com/):

```bash
cd "/Users/iramos/Desktop/Cursor "
gh repo create weekly-staff-meeting --public --source=. --remote=origin --push
```

Then enable **Settings → Pages** as in step 3 above.
