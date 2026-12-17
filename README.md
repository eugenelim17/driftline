# Driftline

[Open the interactive demo](https://eugenelim17.github.io/driftline/) · [Inspect email #0048](https://eugenelim17.github.io/driftline/#playground/migration/gold_0048)

**13 new failures and 12 fixes across 216 support emails.** Changing the model from GPT-4o mini to GPT-4.1 mini took routing accuracy from 88.43% to 87.96%. That one-email drop hides 25 changes in correctness.

In [#0048](https://eugenelim17.github.io/driftline/#playground/migration/gold_0048), both models describe a screen rotation bug. The original sends the customer to technical support. The upgrade sends them to general support. Select a tile to inspect another case or open the Playground to compare the two summaries and prompts.

## Recorded results

Every experiment uses the same 191/216 baseline. The two prompt experiments keep GPT-4o mini.

| Experiment | Correct | Accuracy | Newly broken | Fixed |
|---|---:|---:|---:|---:|
| [Model upgrade](https://eugenelim17.github.io/driftline/#playground/migration/gold_0130) | 190/216 | 87.96% | 13 | 12 |
| [Authentication rule](https://eugenelim17.github.io/driftline/#playground/authentication/gold_0042) | 176/216 | 81.48% | 16 | 1 |
| [Password rule](https://eugenelim17.github.io/driftline/#playground/password/gold_0042) | 186/216 | 86.11% | 5 | 0 |

The two-sided exact McNemar test compares the 13 regressions with the 12 fixes for the upgrade. With p = 1.000, these cases give no clear evidence of an overall accuracy difference. Driftline still flags the 13 new failures for review.

## How it works

This repository hosts the static demo. At build time, Python pairs answers by email ID and checks whether each route is among the accepted categories for that email. React reads the results from files. The ten-email trial replays saved answers, prompt versions stay in your browser tab and history shows recorded runs only. The demo makes no live model calls.

- [Recording validation and SQLite cache](source/backend/store.py.txt)
- [Routing rules and exact McNemar test](source/backend/replay.py.txt)
- [Command-line checks for saved answers](source/backend/checks.py.txt)

## Data and limits

The development set includes 96 emails written and labeled by people and 120 emails adapted from Thought Vector’s [Customer Support on Twitter](https://www.kaggle.com/datasets/thoughtvector/customer-support-on-twitter). The added emails use reference routes based on earlier routing decisions. We ran the same configurations on the two batches at different times. We excluded 24 previously used holdout emails. Ten extra baseline runs cover only the original 96. Human summary ratings apply to 41 specific baseline answers.

The adapted material is shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [data sources and licenses](data-license.txt) and [third-party notices](third-party-notices.txt).
