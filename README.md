# Driftline

[Open the interactive demo](https://eugenelim17.github.io/driftline/) · [Inspect email #0048](https://eugenelim17.github.io/driftline/#playground/migration/gold_0048)

Driftline compares AI responses to the same 96 support emails. A model upgrade raised routing accuracy from 87.50% to 88.54%. That one-email gain hid **six new failures and seven fixes**.

Select a tile to see which route changed. In the Playground, compare the two summaries, switch between recorded experiments, or replay ten selected examples. Replays use saved answers and never call a model. Prompt versions stay in your browser tab.

## How it works

This repository hosts the static demo. Python pairs each answer by email ID and checks it against the human-accepted routes at build time. React reads the resulting files in the browser.

- [Recording validation and SQLite cache](source/backend/store.py.txt)
- [Routing rules and exact McNemar test](source/backend/replay.py.txt)
- [Command-line checks for saved answers](source/backend/checks.py.txt)

The 96 cases are development examples. The two-sided exact McNemar test gives p = 1.000 for the upgrade, so this sample gives no clear evidence of an overall accuracy improvement. The six individual failures still warrant review.

[Data license](data-license.txt) · [Third-party notices](third-party-notices.txt)
