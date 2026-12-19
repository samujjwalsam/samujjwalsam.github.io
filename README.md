# samujjwalsam.github.io — Maintenance & Customization Guide

Personal website of **Samujjwal Ghosh**, built with Markdown, YAML data files, and native GitHub Pages (Jekyll). No external Jekyll plugins or custom build pipelines are required—pushing to `main` publishes automatically.

> Note: This `README.md` is excluded from the published site via `_config.yml`.

## 1. Repository Map

```text
samujjwalsam.github.io/
├── _config.yml                  # Global settings: name, email, social links, nav, avatar, formspree_id
├── _data/
│   ├── news.yml                 # "News and Updates" items on the home page
│   ├── whatido.yml              # "What I Do" boxes (icon, title, description, tags)
│   ├── experience.yml           # Experience Timeline & Education (with tags)
│   ├── research.yml             # "Research Snapshot" cards (period, count, papers, tags)
│   ├── publications.yml         # Papers, model links, tags, and BibTeX (/publications/)
│   └── talks.yml                # YouTube talks/tutorials with inline thumbnail playback & tags
├── _includes/
│   ├── header.html              # Sticky top navigation + dark/light mode toggle
│   ├── footer.html              # Footer copyright, last-updated date, and links
│   ├── social-icons.html        # SVG social logo buttons
│   ├── tags.html                # Universal reusable tag pill list component
│   └── youtube-cards.html       # Click-to-play YouTube thumbnail embed component
├── _layouts/
│   └── default.html             # Base HTML wrapper, <head>, and theme toggle script
├── assets/
│   ├── css/style.css            # All colors, typography, card styles, timeline, and contact form
│   └── img/                     # Place avatar.jpg here for your headshot
├── index.html                   # Home page (renders all YAML data cleanly without Markdown HTML quirks)
├── publications.md              # Year-grouped Publications page with expandable BibTeX
├── talks.md                     # Teaching & Talks page
└── cv.md                        # Experience, Education, Technical Focus, and Recognition
```

## 2. Editing Content (YAML & Markdown)

### A. Profile, Social Links & Headshot (`_config.yml`)
- **Add a headshot:** Save your square portrait to `assets/img/avatar.jpg` and uncomment `avatar: "/assets/img/avatar.jpg"` in `_config.yml`.
- **Contact Me section:** Styled with its own tinted surface (`--contact-bg` and `--contact-border` in `assets/css/style.css`). Update the email or Calendly URL in `_config.yml` (comment out `calendly:` to hide the booking button).

### B. Universal Tags (Works Across Components)
Every major data file supports a `tags:` list rendered via `_includes/tags.html`:
- `_data/whatido.yml` (What I Do boxes)
- `_data/experience.yml` (Experience Timeline cards)
- `_data/research.yml` (Research Snapshot cards)
- `_data/talks.yml` (YouTube Talk cards)
- `_data/publications.yml` (Optional `tags:` field on any paper)

Add or remove tags in YAML like this:
```yaml
tags:
  - "LLMs"
  - "Agentic AI"
  - "vLLM"
```

### C. News & Updates (`_data/news.yml`)
Add new updates at the top of `_data/news.yml`. The first 5 show by default; older items expand via **Show more**.

### D. What I Do (`_data/whatido.yml`)
Edit or add cards under `_data/whatido.yml`. Supported `icon:` values are `"llm"`, `"agents"`, and `"graph"` (defined as inline SVGs in `index.html`).

### E. Experience Timeline (`_data/experience.yml`)
Set `current: true` on your current role to highlight its timeline dot and card border in your accent color.

### F. Research Snapshot (`_data/research.yml`)
Add or update thematic research tracks with `period`, `count`, `title`, `summary`, `papers`, and `tags`.

### G. Publications (`_data/publications.yml`)
Add new papers at the top with `id`, `title`, `authors`, `venue`, `badge`, `year`, `links`, optional `tags`, and `bibtex`. Papers are grouped automatically by `year` on `/publications/`.

### H. YouTube Talks (`_data/talks.yml`)
Add a talk with its 11-character `youtube_id`. Thumbnails and direct inline playback are handled automatically by `_includes/youtube-cards.html`.

### I. Reusable Highlight Callout (`_includes/highlight.html`)
Drop a highlighted callout box onto any page whenever you want to feature a release, talk, or announcement:

```liquid
{% include highlight.html
   badge="Featured"
   title="Highlight Heading"
   text="Short description with optional <strong>bold</strong> or links."
   cta_label="Learn More"
   cta_url="/publications/"
%}
```
Pass `variant="subtle"` for a neutral card background instead of the accent tint.

## 3. Customizing Formatting, Colors & Layout (`assets/css/style.css`)

- **Colors & Light/Dark Mode:** Edit CSS variables in `:root` (light) and `[data-theme="dark"]` (dark): `--accent`, `--bg`, `--bg-subtle`, `--surface`, `--border`, `--text`.
- **Social Icon Size:** Adjust `.social-icons-lg .social-icon-btn` width/height and SVG size.
- **Grid Columns:**
  - `.whatido-grid` (`repeat(3, 1fr)`)
  - `.snapshot-grid` (`repeat(2, 1fr)`)
  - `.talks-grid` (`repeat(auto-fit, minmax(265px, 1fr))`)
  - `.contact-box` (`1fr 1.15fr`)
- **Reordering Home Sections:** Open `index.html` and move any `<section class="section">...</section>` block up or down.

## 4. Publishing Updates

```bash
git add .
git commit -m "Update website"
git push
```
Hard-refresh your browser (`Cmd + Shift + R`) after ~1 minute to see the latest CSS and layout changes.
