# samujjwalsam.github.io

Personal academic &amp; research website of **Samujjwal Ghosh**, built with Markdown and native GitHub Pages (Jekyll).

## Structure (Where to Edit)

- `_config.yml` — Site title, tagline, email, social links, navigation, and optional headshot path (`assets/img/avatar.jpg`).
- `index.md` — Home / About page: floating profile card, bio prose, Current Research Interests (with selected papers), and News &amp; Updates.
- `_data/news.yml` — Reverse-chronological news feed (first 6 items show by default, rest expand via "Show more").
- `_data/publications.yml` — Publications list with BibTeX entries (automatically grouped by year on `/publications/`).
- `_data/experience.yml` — Work experience and education timeline rendered on `/cv/`.
- `achievements.md` — Awards, invited talks, and international summer schools.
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
