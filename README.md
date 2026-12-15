# watermusic-games-4

Shard 4 of 5 for the watermusic game shelf: **24 games,
208 MB**, hardlinked out of the mirror by
`scripts/split-shards.py` so no single GitHub Pages site carries the whole 1 GB.

The games sit under `gamehosting/3kh0/<slug>/`. The shelf reads
`data/shards.json` and asks for `gamehosting/3kh0/<slug>/index.html` on this repo,
so do not rename the folder.

## publish it

```bash
git init -b main
git add -A
git commit -m "Shard 4: 24 games"
git remote add origin https://github.com/excusemisr/watermusic-games-4.git
git push -u origin main
```

Then **Settings → Pages → Source: Deploy from a branch → main / (root)**. The
repo has to be public unless the account has Pages on private repos.
`https://excusemisr.github.io/watermusic-games-4/` should list the same games as this file.
