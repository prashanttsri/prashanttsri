# Profile README Setup & Customization

This repository powers the GitHub profile at `https://github.com/prashanttsri`.

## Repository Structure

```text
prashanttsri/
├── README.md
├── SETUP.md
└── assets/
    ├── obsidian-hero.svg
    ├── about-panel.svg
    ├── section-divider.svg
    ├── tech-stack.svg
    ├── analytics-header.svg
    ├── footer.svg
    ├── social-github.svg
    ├── social-linkedin.svg
    ├── social-instagram.svg
    ├── social-email.svg
    └── bento/
        ├── cloud-card.svg
        ├── devops-card.svg
        ├── software-card.svg
        └── database-card.svg
```

## Why Self-Hosted SVGs?

GitHub strips custom CSS/JS inside `README.md` and rate-limits high volumes of simultaneous external badge requests (such as `img.shields.io`), which can cause broken blue alt-text links. Storing all graphics as local SVGs inside `assets/` guarantees:

- Instant, reliable rendering with zero rate limits
- Consistent obsidian dark glassmorphism color system
- Clean hairline metallic borders and controlled `#8B5CF6` / `#B794F6` / `#7DD3FC` accents

## Color Palette

| Role | Hex |
| --- | --- |
| Absolute Black | `#030303` |
| Obsidian Black | `#08090C` |
| Dark Surface | `#101116` |
| Glass Surface | `#18191F` |
| Graphite | `#25262D` |
| Metallic Border | `#393B44` |
| Chrome Silver | `#BFC3CC` |
| Primary Text | `#F5F5F7` |
| Secondary Text | `#92949F` |
| Iridescent Purple | `#8B5CF6` |
| Soft Lavender | `#B794F6` |
| Subtle Ice Blue | `#7DD3FC` |

## Customizing

- **Hero text / tagline:** Edit `assets/obsidian-hero.svg`.
- **About copy:** Edit both `assets/about-panel.svg` and the accessible blockquote in `README.md`.
- **Bento focus cards:** Edit the files under `assets/bento/`.
- **Tech stack pills:** Edit `assets/tech-stack.svg` (`pCore` = purple core focus dot, `pExp` = chrome exploring/exposure dot).
- **Featured projects:** Update the 2×2 table in `README.md`.
- **Analytics cards:** Dynamic stats use `github-readme-stats.shion.dev`, `streak-stats.demolab.com`, `github-readme-activity-graph.vercel.app`, and `komarev.com`.
