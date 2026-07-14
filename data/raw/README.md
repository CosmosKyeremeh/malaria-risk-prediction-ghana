# data/raw

Raw data is intentionally **not committed** to this repository (see root
`.gitignore`) — for two reasons: file size, and because redistribution rights for
the Kaggle-hosted dataset haven't been independently verified.

## To reproduce: download the dataset yourself

1. Create a Kaggle account and API token (Kaggle account settings → "Create New API
   Token" → downloads `kaggle.json`).
2. Place `kaggle.json` in your user profile's `.kaggle/` folder (never commit this
   file — it's already in `.gitignore`).
3. From the project root, with the `malaria-ml` conda environment active, download
   the dataset via the Kaggle CLI (exact command to be added once the specific
   Kaggle dataset slug is confirmed in Phase 4).
4. Place the downloaded CSV(s) in this folder (`data/raw/`).

This keeps the repository lightweight and makes the data acquisition step an
explicit, documented, reproducible action — rather than an invisible file sitting in
git history.
