# Kaggle Playground packaging notes

Checked 28 November 2026 against the official [Pokémon TCG AI Battle Challenge Playground](https://www.kaggle.com/competitions/the-pokemon-company-ptcg-ai-battle-challenge-playground). Nothing has been submitted and the rules have not been accepted.

## Current deadlines and runtime

- Entry and team merger deadline: 1 January 2027 at 11:59 PM UTC.
- Final submission deadline: 8 January 2027 at 11:59 PM UTC.
- Post-deadline evaluation is scheduled through 22 January 2027.
- The archive limit is 197.7 MiB. The runtime provides two virtual CPUs, 12.2 GiB of memory and 11.8 GiB of disk.
- Kaggle allows five uploads per day and keeps the latest two agents active.

## Required archive shape

The uploaded `.tar.gz` needs `main.py` and `deck.csv` at its top level. Kaggle places the files in `/kaggle_simulations/agent/` and first runs a self-play validation game. The current repository has neither required file, so it cannot be packaged without implementation work.

## Local implementation gate

1. Choose one legal competition deck and record where its card list came from. Do not reuse restricted card data outside what the live rules permit.
2. Add a top-level agent entry point that accepts the CABT observation and configuration and returns legal option indices without depending on the repository layout.
3. Export only the inference code and weights the entry point needs. Keep training code, reports, replays and development dependencies out of the archive.
4. Test self-play and both seats against CABT's first-option agent in the exact Kaggle-style working directory.
5. Measure cold start, decision latency, peak memory and final archive size on Linux.
6. Inspect the archive contents before upload and confirm that it contains no secrets, personal paths, research drafts or generated caches.

Accepting the competition rules, joining, uploading and activating an agent are external actions and require the user's explicit approval.
