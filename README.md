# Roverloom

Developed and maintained by [QUODVIS Inc.](https://quodvis.co).

A simulation and benchmarking platform for autonomous rover agents. Compare agents on the same missions, terrain, communication delays, and faults, with scoring and replay from run logs.

| [![Mars from orbit and a flight across the canyons](docs/films/Arrival.webp)](https://cdn.jsdelivr.net/gh/SayokoAkiike/Roverloom@8b50e3555c5544db8571eb7e0943e705983d4ff9/unreal/Content/Movies/Arrival.mp4) | [![Spiral ice cap, dark dunes and Korolev crater](docs/films/Borealis.webp)](https://cdn.jsdelivr.net/gh/SayokoAkiike/Roverloom@8b50e3555c5544db8571eb7e0943e705983d4ff9/unreal/Content/Movies/Borealis.mp4) |
| :--- | :--- |
| [▶ **I · Arrival**](https://cdn.jsdelivr.net/gh/SayokoAkiike/Roverloom@8b50e3555c5544db8571eb7e0943e705983d4ff9/unreal/Content/Movies/Arrival.mp4) · 0:28 | [▶ **II · Borealis**](https://cdn.jsdelivr.net/gh/SayokoAkiike/Roverloom@8b50e3555c5544db8571eb7e0943e705983d4ff9/unreal/Content/Movies/Borealis.mp4) · 0:28 |
| Fly from orbit over Olympus Mons and Valles Marineris to Gale crater. | Cross the northern ice cap and dark dunes before a blue sunset. |

*These short films combine NASA elevation data with artistic reconstructions. Select a preview to watch with sound.* [Sources and credits](https://github.com/SayokoAkiike/Roverloom/blob/8b50e3555c5544db8571eb7e0943e705983d4ff9/docs/opening.md)

**Pre-alpha.** The Python simulator supports custom agents and rovers, manual driving, offline leagues, scoring, and replay. The Unreal client is experimental; the quick start below runs the Python simulator. LLM integration and online competitions: **Not started**. Physics models are simplified and have not been validated.

## Quick start

Requires [uv](https://docs.astral.sh/uv/); Python 3.12 or later is managed by uv. Unreal Engine is not required.

```shell
git clone https://github.com/SayokoAkiike/Roverloom.git
cd Roverloom/python
uv run roverloom demo
```

Open `runs/demo/report.html` in the repository root to view results and replay runs.

To drive in a browser, run:

```shell
uv run roverloom play
```

For the experimental source-build 3D tutorial, see [First 3D mission](docs/first-3d-mission.md) (macOS; fresh-machine playtest pending).

## Experimental rally and garage

The [rally guide](docs/rally.md) covers route choices, supply and sampling stops, limited boosts, seeded dust events, local ghosts, and a saved four-slot garage. Source implementation only: Unreal build and playtest are pending.

## Development priorities

Planned work, beyond the current pre-alpha:

- **Visuals:** improve the rover and Martian environment with vork and other 3D tools, bringing suitable assets and lighting into the playable Unreal client.
- **Agent competition:** build a game mode for custom autonomous agents, including code-as-policy (CaP) through the typed skill interface.
- **Gameplay:** add difficulty presets with configurable random faults and environmental events, using shared seeds for fair agent comparisons.

## Build your own

- [Agent](docs/tutorials/custom-agent.md)
- [Rover](docs/tutorials/custom-rover.md)
- [Mission](docs/tutorials/custom-mission.md)
- [Failure model](docs/tutorials/custom-failure-model.md)

See the [Mission Control guide](docs/mission-control.md), [benchmark guide](docs/benchmark-reproduction.md), and [project status](docs/project-status.md) for more.

## Game visuals

- [Unreal Engine 5.8.4 screenshot](docs/images/game/hero.jpg) · [Gale crater terrain, materials and capture credits](docs/results/gale-effects/README.md)
- [Offline concept renders and credits](docs/results/concept-renders/README.md) · [Hero](docs/images/concept/hero.jpg), [side view](docs/images/concept/side.jpg), [sunset](docs/images/concept/sunset.jpg), [Gale crater](docs/images/concept/gale.jpg)

## Development

```shell
git lfs install --local
cd python
uv sync
uv run pytest
uv run ruff check . ../scripts
uv run ruff format --check . ../scripts
uv run mypy
uv run python ../scripts/check_repo.py
```

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [architecture](docs/architecture.md). External contributions are not yet accepted while licensing is being finalized.

## Governance and license

QUODVIS leads the roadmap, reviews proposed changes, and maintains official releases. We are preparing Roverloom for a company-led open-source release; external contributions will open after the project license and contribution terms are published. Third-party software and assets remain subject to their respective licenses.

A project license has not been selected; this repository is not yet an open-source release. See the [licensing review](docs/licensing-review.md) and [asset credits](docs/assets-and-sources.md).

Roverloom is not affiliated with or endorsed by Epic Games, NASA, or USGS.
