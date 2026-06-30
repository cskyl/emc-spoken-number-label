# EMC spoken-number labeling

Crowd verification of spoken numeric facts mined from short speech-video clips, for the
EMC-Bench audio-visual benchmark. Each item embeds a YouTube clip (a 20–80 s section) and
asks whether the speaker actually **says** the claimed number — so the benchmark gold is
verified by humans, independently of any model being tested.

## Label
Open the site (GitHub Pages), enter your name, and for each clip press **1** (correct) /
**2** (wrong → type the real number) / **3** (unclear). `j`/`k` navigate. The claimed phrase
is highlighted in the transcript. Progress autosaves in your browser.

When done (or partway): **⬇ Download** the JSON, or **☁ Save to repo** (paste a fine-grained
GitHub token with this repo's *Contents: Read/Write*; it commits `results/emclabel_<name>.json`).

## Files
- `index.html` — the labeling app · `data.js` / `data.json` — 161 facts to verify
- `results/` — submitted label JSONs
