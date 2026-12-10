# MundiNeuro Project Page (`gh-pages` branch)

This folder tracks the **`gh-pages`** branch of [`yichangliu1224/MundiNeuro`](https://github.com/yichangliu1224/MundiNeuro) and publishes directly to:

**https://yichangliu1224.github.io/MundiNeuro/**

The **`main`** branch of the same repository is kept clean for releasing the paper's code and checkpoints.

## Directory Structure

```text
MundiNeuro_Website/
├── index.html                        # Single editable HTML file (HTML + CSS + JS)
├── README.md                         # Editing & update instructions
└── assets/
    ├── figures/                      # High-res PNGs rendered from original standalone PDFs
    ├── pdfs/                         # Original standalone vector PDF figures
    └── videos/
        ├── MundiFlow_on_MundiNeuro/  # 6 paired GT & MundiFlow MP4 demos (with audio)
        └── MundiFlow_on_CineBrain/   # 6 paired GT & MundiFlow MP4 demos (with audio)
```

## Quick Editing & Publishing (`gh-pages`)

1. Edit `index.html` (search `TODO` for venue badge, authors, arXiv/Data/Code links, and BibTeX).
2. Push updates to `gh-pages`:
   ```bash
   cd /Users/charley_cc/Documents/AAAI27/MundiNeuro_Website
   git add .
   git commit -m "Update MundiNeuro project page"
   git push
   ```
3. GitHub Pages automatically rebuilds `https://yichangliu1224.github.io/MundiNeuro/` within ~30 seconds.
