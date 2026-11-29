# CE-VAULT-SYNC

VaultSync landing page (GitHub Pages: https://rmas-ce.github.io/CE-VAULT-SYNC/).

- `index.html` — the hub. Tools, guides and tutorials are listed in the `TOOLS`, `GUIDES` and `SIMS` lists near the top of the script; update `SITE.updated` when you change something.
- `guides/` — merchandising guide PDFs and their cover `.jpg` (same file name).
- `images/` — social preview (`og-cover.png`) and the training poster (`training-poster.webp`).
- `training-posm/` - POSM Checking video training (TS form and dashboard), made from the `VS-POSM-CHECKING-TRAINING` folder. The Viewer hub has its own dashboard-only version.
- `training/` — video training with AI SAM (`index.html` + recorded voice packs in `voice/`). Do not edit here: it is made from the `VS-INVENTORY-TRAINING` folder with `python tools/publish.py ..\CE-VAULT-SYNC\training`.
