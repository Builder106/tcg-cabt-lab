<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="TCG CABT Lab: compact agents for the Pokémon TCG. Fixed opponent pool 55.8%, diverse opponent pool 62.8% over 360 held-out games." src="assets/banner-dark.svg">
</picture>

# TCG CABT Lab

[![CI](https://github.com/Builder106/tcg-cabt-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/Builder106/tcg-cabt-lab/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](#license)

TCG CABT Lab studies compact agents for the 60-card Pokemon Trading Card Game. The main question is whether training against varied opponents helps an agent play against deck families it has never seen during training.

## Results

The project uses the CABT 1.0.0 simulation engine (`kaggle-environments==1.33.0`) with verified binaries on Linux ARM64, Linux x86_64, and macOS. The pinned catalog has 1,431 cards and 1,755 attacks, both checksum-verified. The evaluation code keeps the six canonical elemental deck families separate across training, tuning, and held-out tests, and includes `RandomAgent`, `FirstAgent`, and `HeuristicAgent` as reference agents.

The first controlled study uses an 88-dimensional option-scoring MLP ($88 \to 32 \to 1$, 2,881 parameters), He-normal initialization, and Adam. Inference takes 0.0285 ms in the resource benchmark, below the 50 ms budget, and the model uses 1.8 KB against a 512 MiB budget.

The run of record used three training seeds per arm and 360 matched-pair games with reversed seating on two held-out deck families, `psychic-mewtwo` and `colorless-snorlax`:

- `fixed-opponent-pool`: 55.83% (95% CI [48.53%, 62.89%])
- `diverse-opponent-pool`: 62.78% (95% CI [55.52%, 69.50%])
- difference: +6.95 points (95% CI [-3.17, +17.07])

The interval includes zero, so this run does not show a measurable advantage for the diverse pool at the same sample budget. Two earlier runs also found no significant difference. The run of record fixed a bug that had made the imitated teacher play only its default training deck.

Four preregistered follow-ups used 30 training seeds per arm and 7,200 games each:

- Study A copied a board-agnostic teacher. The difference was -1.22 points (95% interval [-3.78, +1.33]), equivalent within the preregistered plus or minus 5-point margin. See [`docs/analysis-plan.md`](docs/analysis-plan.md) and `experiments/scaled/`.
- Study B used a board-reading teacher. The difference was +1.40 points (95% interval [-0.67, +3.58]), again equivalent within plus or minus 5 points. Students agreed with the teacher on about 61% of held-out decisions. See [`docs/analysis-plan-board.md`](docs/analysis-plan-board.md) and `experiments/board/`.
- Study C used REINFORCE for 400 games from the imitation checkpoints. The difference was -1.60 points (95% interval [-3.69, +0.61]). The policies barely moved, so this is a result at that budget, not evidence that learning from play never changes the outcome. See [`docs/analysis-plan-rl.md`](docs/analysis-plan-rl.md) and `experiments/rl/`.
- Study D used learning from play for 2,000 games from random weights. Training scores rose in 25 of 30 seeds per arm. The held-out difference was +0.15 points (95% interval [-5.04, +5.29]), just within the plus or minus 5-point margin. See [`docs/analysis-plan-rl-long.md`](docs/analysis-plan-rl-long.md) and `experiments/rl-long/`.

## Public showcase

The public showcase is live at <https://tcg-cabt-lab.vercel.app>. Its source is in [`web/`](web/). The site shows all 360 held-out games as cards that can be sorted by training pool, deck, opponent, seat, ending, or checkpoint. Each game can be replayed decision by decision from the AI's view or as a spectator.

The static Astro site is built from `experiments/`:

```sh
cd web
npm ci
npm run build
npm run preview
```

Vercel deploys the site from GitHub: pushes to `main` go to production and pull requests get a preview. [`web/README.md`](web/README.md) covers the build and deploy settings.

All artwork on the site is original, drawn in Glaxnimate and rendered in Blender. See [`web/design/README.md`](web/design/README.md). Complete metrics and checkpoint weights are recorded in [`experiments/ml-experiment-report.json`](experiments/ml-experiment-report.json).

Read the [research plan](RESEARCH.md), [roadmap](ROADMAP.md), and [showcase brief](docs/showcase.md).

## Quick start

Use Python 3.12 and uv 0.12.5:

```sh
uv sync --frozen --group dev
```

### Run the controlled experiment

Execute the full training suite and evaluate checkpoints on held-out deck families:

```sh
uv run tcg-cabt-lab experiment --checkpoints-dir experiments/checkpoints --report-out experiments/ml-experiment-report.json
```

### Profile the policy

Measure representation extraction latency, dimensionalities, and memory footprints:

```sh
uv run tcg-cabt-lab profile
```

### Train a checkpoint

Train a compact policy against an opponent pool variant:

```sh
uv run tcg-cabt-lab train --variant fixed-opponent-pool --seed 11 --steps 400 --out ckpt.json
```

### Run a tournament

Execute a paired tournament across agents and deck families, generating a leaderboard and matchup grid:

```sh
uv run tcg-cabt-lab tournament --pilot --out experiments/baseline-pilot-report.json
```

### Check deck family splits

Verify disjointness across training, tuning, and held-out test splits:

```sh
uv run tcg-cabt-lab splits
```

### Run a simulated battle

Simulate a full game between two random agents with reproducible seeds and export the structured game log:

```sh
uv run tcg-cabt-lab battle --seed-p0 11 --seed-p1 22 --bo 1 --out battle.json
```

### Check the card catalog

Verify the 1,431 cards in the pinned CABT catalog:

```sh
uv run tcg-cabt-lab catalog
```

### Validate a deck

Validate a 60-card deck and display its composition:

```sh
uv run tcg-cabt-lab deck
```

### Smoke-test selection

Sample choice indices from a standalone observation JSON without starting the simulator:

```sh
uv run tcg-cabt-lab sample examples/selection.json --seed 11
```

The sampler can also be imported with a caller-owned random generator:

```python
from random import Random

from tcg_cabt_lab.baseline import choose_random_action

action = choose_random_action(observation, Random(11))
```

Keep the generator alive across decisions when integrating an agent. The CLI creates a fresh generator for each invocation. Full simulator runs must check that actions are accepted by the pinned engine.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/tcg_cabt_lab/` | Feature representations, policy models, training, battle runner, tournament evaluation, and CLI |
| `tests/` | Unit and integration tests for representation, policy, training, battle, deck, catalog, and CLI |
| `examples/` | Synthetic choice request for the smoke test |
| `experiments/` | Frozen study settings, checkpoints with weights provenance, baseline reports, and ML experiment results |
| `RESEARCH.md` | Question, empirical findings, controls, evaluation, data policy, and sources |
| `ROADMAP.md` | Milestones and completion criteria |
| `docs/showcase.md` | Public tournament and match-viewer brief |
| `JOURNAL.md` | Decisions behind the project |

Runtime dependencies include the pinned CABT simulation environment and NumPy. Checkpoint JSON weights and experiment reports are tracked with full provenance.

## License

Project code is licensed under [MIT](LICENSE). CABT, competition inputs, Pokemon assets, datasets, and model weights retain their own terms. The project license does not grant rights to redistribute those materials.
