# MundiNeuro Project Page

Static academic project page for **MundiNeuro: Joint Audiovisual Brain Decoding from Synchronous EEG-fMRI with Open-Domain Naturalistic Stimuli**.

## Directory Structure

```text
MundiNeuro_Website/
├── index.html                        # Single editable HTML file (HTML + CSS + JS)
├── README.md                         # Editing & deployment instructions
└── assets/
    ├── figures/                      # High-res PNGs rendered from original standalone PDFs
    ├── pdfs/                         # Original standalone vector PDF figures
    └── videos/
        ├── MundiFlow_on_MundiNeuro/  # 6 paired GT & MundiFlow MP4 demos (with audio)
        └── MundiFlow_on_CineBrain/   # 6 paired GT & MundiFlow MP4 demos (with audio)
```

## Quick Editing Checklist (`index.html`)

Search for `TODO` in `index.html` to update:
1. **Venue Badge**: Replace the badge text when accepted (e.g., `AAAI 2027`).
2. **Authors & Affiliations**: Uncomment and edit the author template block once de-anonymized.
3. **Links (`arXiv`, `Data`, `Code`)**: Paste URLs into `href=""` on the three CTA buttons (and footer icons).
4. **BibTeX**: Update author names, venue, and arXiv ID inside `#bibtexCode`.

## Local Preview

```bash
cd /Users/charley_cc/Documents/AAAI27/MundiNeuro_Website
python3 -m http.server 8000
# Open http://localhost:8000 in your browser
```

## Deploy to `https://yichangliu1224.github.io/MundiNeuro/`

1. Create a new **public** GitHub repository named `MundiNeuro` under account `yichangliu1224`.
2. Push this folder to the repository:
   ```bash
   cd /Users/charley_cc/Documents/AAAI27/MundiNeuro_Website
   git init
   git add .
   git commit -m "Initial MundiNeuro project page"
   git branch -M main
   git remote add origin https://github.com/yichangliu1224/MundiNeuro.git
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
4. Wait 1–2 minutes, then visit `https://yichangliu1224.github.io/MundiNeuro/`.
