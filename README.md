# Running Dashboard — running.coltonriley.com

Static single-file dashboard (`index.html`) served by GitHub Pages.
All data is embedded (activities + run-stream digests + Apple Health) — no runtime/API needed on the web.

## Editing
Edit `index.html`, commit, push. GitHub Pages redeploys in ~1 min.
The canonical source and the data-regeneration scripts live in the Obsidian vault:
`C:\Users\cr\Alpha Vault\Alpha Vault\Running\` (index.html, rebuild_islands.py, health_ingest.py, digest_streams.py, strava.db).

## Data updates
The daily `strava-db-sync` task regenerates `index.html` from the local DB and
copies it here, then commits + pushes to publish.
