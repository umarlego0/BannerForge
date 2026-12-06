<div align="center">

![BannerForge Banner](./github-banner.svg)

![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-deployed-3fb950?style=flat-square&logo=github)
![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-zero_deps-f7df1e?style=flat-square&logo=javascript)
![SVG](https://img.shields.io/badge/Output-Pure_SVG-ff6b6b?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-58a6ff?style=flat-square)

**A zero-dependency, single-file browser studio for designing animated SVG banners, profile headers, and tech-stack badge rows — ready to drop into any GitHub README.**

[**Open Studio →**](https://your-username.github.io/bannerforge) · [Report Bug](issues) · [Request Feature](issues)

</div>

---

## ✨ Features

- **6 Quick-Start Templates** — Cyberpunk Terminal, Minimalist Open-Source, Retro Pixel Arcade, Sunset Glassmorphism, Matrix Hacker Wave, Clean Light Mode — all one-click ready
- **Pure SVG Output** — Banners stay crisp at any DPI and retain CSS/SMIL animations when embedded in a GitHub `README.md`
- **Live Preview** — See exactly how your banner looks inside a mock GitHub README frame, with both Dark and Light theme toggles
- **Text Animations** — Typewriter cursor, Smooth Fade-Up, Neon Pulse, and Gradient Shimmer — all rendered with native SVG `<animate>` tags
- **Background Options** — Solid, Linear Gradient, Radial Gradient, and Animated Gradient Shift with up to 3 color stops and angle control
- **Pattern Overlays** — Dot Matrix, Cyber Grid, Diagonal Stripes, Circuit Nodes, Floating Bokeh Circles
- **Animated SVG Waves** — Single- or double-layer smooth wave paths at the top or bottom of the banner
- **Tech Stack Badge Builder** — Searchable quick-add library of 35+ dev tags (JavaScript, TypeScript, React, Rust, Go, Docker, Unity, Blender…) plus a custom badge creator
- **Export Options** — Download `.svg`, Download `.png` at 2× Retina resolution, Copy Markdown snippet, Copy raw SVG, Copy Data URI
- **State Persistence** — Auto-saves your design to `localStorage` on every change
- **Randomize** — Dice button for instant design inspiration (`R` key shortcut)
- **Zero Dependencies** — Single `index.html` file, no build step, hosts directly on GitHub Pages

---

## 🚀 Quick Start

### Option A: GitHub Pages (recommended)

1. Fork this repository
2. Go to **Settings → Pages → Source: Deploy from branch → `main` / `root`**
3. Your studio is live at `https://your-username.github.io/bannerforge`

### Option B: Local

```bash
# Just open the file — no server needed
open BannerForge.html
# or
python3 -m http.server 8080
```

---

## 🎨 Using Your Banner in a README

After designing and exporting:

1. Place `github-banner.svg` in your repository root
2. Paste this into your `README.md`:

```markdown
<div align="center">

![Banner](./github-banner.svg)

</div>
```

> **Tip:** SVG files with SMIL `<animate>` tags animate directly in GitHub READMEs — no GIF needed!

---

## 🗂️ File Structure

```
bannerforge/
├── BannerForge.html   # Complete self-contained studio (single file)
├── README.md          # This file
└── github-banner.svg  # Your exported banner (after design)
```

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `R` | Randomize design |
| `Ctrl / ⌘ + S` | Download SVG |

---

## 🛠️ Tech Stack

- **Vanilla HTML5 / CSS3 / ES6+** — no frameworks, no bundler
- **Pure SVG** rendering with embedded `<style>` keyframes and SMIL `<animate>` elements
- **CSS Custom Properties** for the full design token system
- **Web Clipboard API** with `execCommand` fallback for broad browser support
- **Canvas API** for PNG 2× Retina export via SVG → `<canvas>` → PNG blob

---

## 📄 License

MIT © your-username
