# samujjwalsam.github.io

Personal website of **Samujjwal Ghosh**, built with Markdown and native GitHub Pages (Jekyll).

## Structure (Where to Edit)

- `_config.yml` — Name, role, email, social links (including Calendly), navigation, and optional headshot path (`assets/img/avatar.jpg`).
- `index.md` — Home page: Intro + SVG social icons, News & Updates, What I Do (capability cards + tech tags), Experience Timeline, Research Snapshot, Teaching & Talks, and Contact Me.
- `_data/news.yml` — Reverse-chronological news feed (first 5 show by default; older items expand with "Show more").
- `_data/publications.yml` — Publications with Paper, Model, and BibTeX links (grouped automatically by year on `/publications/`).
- `_data/talks.yml` — YouTube talks and tutorials (just add a `youtube_id` to render a playable thumbnail embed).
- `_data/experience.yml` — Work experience timeline and education rendered on both the home page and `/cv/`.
- `publications.md`, `talks.md`, `achievements.md`, `notes.md`, `cv.md` — Top-level pages.
- `_posts/YYYY-MM-DD-title.md` — Blog posts and paper summaries listed on `/notes/`.
- `assets/css/style.css` — Layout, typography, and light/dark color tokens.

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
