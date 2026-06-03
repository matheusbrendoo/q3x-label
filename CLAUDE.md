# Q3X Label — Claude Code Instructions

## Project Overview
Static website for Q3X Label, an underground electronic music label from Brazil.
Single `index.html` file. No framework, no build step, no backend.
Deploy target: Vercel, Netlify, or GitHub Pages (any static host).

## Stack
- Pure HTML5 + CSS3 + Vanilla JS
- Google Fonts (Bebas Neue + DM Mono) loaded via CDN
- YouTube and SoundCloud embeds (no API keys needed)
- Zero npm dependencies, zero build pipeline

## File Structure
```
/
├── index.html       ← the entire site
├── CLAUDE.md        ← this file
└── README.md        ← deploy instructions (see below)
```

## How to Run Locally
```bash
# Option 1 — Python (usually pre-installed)
python3 -m http.server 3000
# Then open http://localhost:3000

# Option 2 — Node (if installed)
npx serve .
```

## Design System

### Colors (CSS variables in :root)
| Variable         | Value     | Usage                        |
|------------------|-----------|------------------------------|
| `--black`        | `#000000` | Background                   |
| `--white`        | `#ffffff` | Primary text highlights      |
| `--off-white`    | `#e8e8e2` | Body text                    |
| `--gray-dim`     | `#2a2a2a` | Borders, subtle dividers     |
| `--gray-mid`     | `#666666` | Secondary text               |
| `--gray-light`   | `#aaaaaa` | Tertiary text                |
| `--accent`       | `#c8f542` | Green-lime accent, all CTAs  |

### Typography
- **Display / Headlines:** `Bebas Neue` — all large titles, nav logo, numbers
- **Body / UI:** `DM Mono` — all body text, labels, mono details

### Sections (in order)
1. `#hero` — full-height hero with ticker animation
2. `#manifesto` — label origin story, left grid number + right text
3. `#artists` — artist roster cards
4. `#archive` — embedded sets and mixes (YouTube + SoundCloud)
5. `#signal` — editorial content (Signal issues)
6. `#store` — CTA redirecting to q3x.com.br
7. `footer` — logo, nav links, copyright

---

## How to Update Each Section

### Add a new Artist
Find the `#artists` section. Duplicate the `.artist-card` div.
Update these fields inside the new card:

```html
<!-- Artist index number -->
<p class="artist-index">Artist — 002</p>

<!-- Artist name -->
<h2 class="artist-name">NAME</h2>

<!-- Genre tag -->
<p class="artist-genre">GENRE — SUBGENRE</p>

<!-- Bio text -->
<p class="artist-bio">Bio text here.</p>

<!-- The glyph in the visual panel (can be a letter, symbol, number) -->
<div class="artist-glyph">X</div>

<!-- Links — duplicate .artist-link items as needed -->
<a href="URL" target="_blank" class="artist-link">Platform Name</a>
```

---

### Add a new Archive item (set/mix)

Inside `.archive-grid`, add a new `.archive-item` div:

**SoundCloud embed:**
```html
<div class="archive-item reveal">
  <div class="archive-meta">
    <span class="archive-index">Mix — 004</span>
    <span class="archive-platform">SoundCloud</span>
  </div>
  <div class="archive-title">TRACK TITLE</div>
  <div class="embed-wrap sc">
    <iframe
      src="https://w.soundcloud.com/player/?url=https%3A//soundcloud.com/USER/TRACK-SLUG&color=%23c8f542&auto_play=false&hide_related=true&show_comments=false&show_user=false&show_reposts=false&show_teaser=false"
      allow="autoplay"
      title="TITLE">
    </iframe>
  </div>
</div>
```

**YouTube embed:**
```html
<div class="archive-item featured reveal">
  <div class="archive-meta">
    <span class="archive-index">Set — 002</span>
    <span class="archive-platform">YouTube</span>
  </div>
  <div class="archive-title">TITLE</div>
  <div class="embed-wrap yt">
    <iframe
      src="https://www.youtube.com/embed/VIDEO_ID?rel=0&modestbranding=1&color=white"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
      title="TITLE">
    </iframe>
  </div>
</div>
```

To get the SoundCloud embed URL: go to the track → Share → Embed → copy the `src` from the iframe.
For YouTube: use the video ID from the URL (e.g. `youtube.com/watch?v=VIDEO_ID`).

---

### Add a new Signal editorial

Inside `.signal-grid`, duplicate a `.signal-card` div:

```html
<div class="signal-card reveal">
  <p class="signal-eyebrow">Issue 002 — CATEGORY</p>
  <h3 class="signal-title">ARTICLE TITLE</h3>
  <div class="signal-body">
    <p>Paragraph one.</p>
    <p>Paragraph two. <strong>Key phrase.</strong></p>
  </div>
  <div class="signal-footer">
    <span class="signal-date">2025</span>
    <span class="signal-read-more">Q3X Editorial</span>
  </div>
</div>
```

For a full-width featured card add class `featured` and use the two-column layout (see existing featured card in the HTML).

---

### Update Store / contact email
Find `href="mailto:contato@q3x.com.br"` — replace with the real email.
The store link `https://www.q3x.com.br` appears in the nav, store CTA, and footer.

---

### Update Manifesto text
Find `#manifesto` section → `.manifesto-body` div. Edit the `<p>` tags directly.
The `<blockquote class="manifesto-quote">` is the pull quote — keep it short and punchy.

---

## Deployment

### Vercel (recommended — free)
```bash
npm i -g vercel
vercel
# Follow prompts. Done.
```

### Netlify (drag and drop)
1. Go to app.netlify.com
2. Drag the entire project folder onto the deploy zone
3. Done. Custom domain in Settings → Domain Management.

### GitHub Pages
```bash
git init
git add .
git commit -m "init"
git remote add origin git@github.com:YOUR_USER/q3x-label.git
git push -u origin main
# Then: GitHub repo → Settings → Pages → Source: main branch → / (root)
```

---

## Editing Guidelines for Claude Code

When asked to edit this site:

1. **Never change the color palette** without being asked — the `--accent` green is intentional brand identity.
2. **Never add a JavaScript framework or bundler** — the whole point is zero build step.
3. **Keep all CSS in the `<style>` block** inside `index.html` — no external stylesheets.
4. **Preserve the `.reveal` class + IntersectionObserver pattern** for scroll animations — all new sections/cards should have `class="reveal"` on them.
5. **Fonts load from Google Fonts CDN** — no self-hosting needed.
6. **Add new sections between `#signal` and `#store`** — store CTA always stays second-to-last.
7. **Section numbering in `.section-tag`** is cosmetic — update it if adding new sections.
8. When adding embeds, always include a descriptive `title` attribute on iframes for accessibility.
