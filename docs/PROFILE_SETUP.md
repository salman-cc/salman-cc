# Profile README setup

This repository (`salman-cc/salman-cc`) renders the public profile at [github.com/salman-cc](https://github.com/salman-cc).

## What renders

`README.md` references a set of SVG cards in `cards/`, plus a short `whoami` text block so the profile is not images only. Every card is a file in this repository. There are no external widget services.

## Cards

| File | What it is |
| :-- | :-- |
| `cards/name.svg` | Header: photo cut out on the cream card, with the name, "Electronics enthusiast" and the university line |
| `cards/heatmap.svg` | Contribution grid for the last year |
| `cards/activity.svg` | Last 12 months as bars, with active days, longest streak and busiest day |
| `cards/now.svg` | What is being worked on now |
| `cards/embedded.svg`, `cards/fpga.svg`, `cards/linux.svg`, `cards/software.svg` | Stack tiles |
| `cards/embedded-projects.svg`, `cards/fpga-vision.svg`, `cards/cam.svg`, `cards/h753zi.svg` | Project cards |
| `cards/footer.svg` | The `git push origin main` bar |
| `cards/link-github.svg`, `cards/link-linkedin.svg`, `cards/link-instagram.svg` | Link buttons |

`assets/` holds the files from the earlier design. Nothing in the README references them any more.

## Regenerating the contribution cards

```bash
python3 .github/scripts/render_cards.py
```

The script reads `data/contributions.json`. With `GITHUB_TOKEN` set it first refreshes that file from the GitHub GraphQL API, then writes `cards/heatmap.svg` and `cards/activity.svg`. `STATIC=1` draws the final frame with no animation. No other card is generated. The rest are edited by hand.

`.github/workflows/update-cards.yml` runs the script every day at `02:41` UTC and commits any change to `cards/` and `data/`, so the grid and the bars stay current on their own. To redraw them by hand before the next run, run the script with a token and commit the result.

## Checks

`.github/workflows/profile-checks.yml` runs on every push and pull request to `main`:

1. Compiles the scripts in `.github/scripts`.
2. Runs `check_readme.py`: every referenced path exists, every SVG parses as XML, every card in `cards/` is referenced by the README, no em dashes or curly quotes, no phrasing from the house-style list, no markup GitHub strips, README under 512 KB.
3. Runs `render_cards.py` twice and compares the diffs: the committed cards must match `data/`, and a second run must change nothing.

To run the same checks locally:

```bash
python3 -m compileall -q .github/scripts
python3 .github/scripts/render_cards.py
python3 .github/scripts/check_readme.py
git diff --check
```

## Workflows

Two are active.

| Workflow | When | What it does |
| :-- | :-- | :-- |
| `profile-checks.yml` | Push and pull request to `main` | Runs the checks above |
| `update-cards.yml` | Daily at `02:41` UTC | Redraws the contribution cards and commits `cards/` and `data/` |

GitHub does not let apps or bots create files under `.github/workflows/`, so workflow files are also kept as templates in `docs/workflow-templates/` and `scripts/enable-automation.sh` copies them into place:

```bash
bash scripts/enable-automation.sh
git add .github/workflows
git commit -m "ci: enable profile automation"
git push
```

The scheduled activity and telemetry workflows were removed. They rewrote marker blocks in the older README, and the current README has no markers for them to write into.
