# samujjwalsam.github.io

Personal website of **Samujjwal Ghosh**, built with Markdown and native GitHub Pages (Jekyll).

## Structure (Where to Edit)

- `_config.yml` — Site title, bio tagline, email, social links, and optional headshot path (`assets/img/avatar.jpg`).
- `index.md` — Home page intro, research focus, and selected highlights.
- `_data/publications.yml` — Publications list (set `selected: true` to show on the home page).
- `_data/experience.yml` — Work experience and education timeline.
- `_posts/YYYY-MM-DD-title.md` — Blog posts and paper summaries (drop any new Markdown file here).
- `publications.md`, `notes.md`, `cv.md` — Top-level pages.
- `assets/css/style.css` — Colors, typography, layout, and light/dark theme tokens.

## Publishing to GitHub Pages

1. Create a **public** repository on GitHub named **`samujjwalsam.github.io`** under your `SamujjwalSam` account.
2. Copy the repository clone URL from GitHub, then run inside this folder:
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "Initial personal website"
   git remote add origin <your-repo-clone-url>
   git push -u origin main
   ```
3. In your GitHub repo, open **Settings → Pages**:
   - Under **Build and deployment → Source**, select **Deploy from a branch**.
   - Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait ~1–2 minutes and open `samujjwalsam.github.io` in your browser.
