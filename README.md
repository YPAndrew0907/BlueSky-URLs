# Bluesky URL search

Search public Bluesky posts for URLs starting with `hxxp`, `hxxps`, or `h[XX]p`. No API key or custom platform list is needed.

1. Keep `requirements.txt` next to `Bluesky_31_posts.ipynb` and open the notebook in Jupyter or VS Code.
2. Set `START_DATE` and `END_DATE` in the first cell (UTC). Both dates are included in full.
3. **Run All**.

`Bluesky_posts.csv` lists each `hostname` once. Its `bluesky_post_url` links to the earliest matching post returned by the search.

The example run (2011-12-03 through 2026-12-03) produced **4,372 rows**. Search coverage may be incomplete.
