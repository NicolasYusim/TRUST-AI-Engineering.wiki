# T.R.U.S.T.

[Try the demo](https://nicolasyusim.github.io/TRUST-AI-Engineering/) · [Read the source](https://github.com/NicolasYusim/TRUST-AI-Engineering) · [Install from PyPI](https://pypi.org/project/trust-ai-engineering/)

Catch stale AI evaluations before you merge. T.R.U.S.T. is a Python CLI that checks whether your saved AI evaluations match the files in a pull request. It runs the required tests and checks the declared results against your thresholds.

```sh
uvx --from trust-ai-engineering trust demo --fifth-case
```

## Choose a starting point

- [Quick start](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Quickstart) walks through the first failing check and a reviewed refresh.
- [CLI reference](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/CLI) helps you choose between checking a saved result and verifying a specific run.
- [GitHub Actions](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Actions) adds the same decision to a pull request.
- [Evaluation integrations](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Integrations) covers external exports and classification scores.
- [Experiments](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Experiments) explains which conclusions are supported by the synthetic fixtures.
- [Privacy and upgrades](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Privacy) covers test IDs, old evidence and SQLite.
- [Films](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Media) shows a real terminal session and the fifth case.
- [Release notes](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Changes) lists what changed in 0.3.3.

For a complete example, open the [component contract](https://github.com/NicolasYusim/TRUST-AI-Engineering/blob/v0.3.3/components/support-ticket-triage/trust.yaml) alongside its [verification guide](https://github.com/NicolasYusim/TRUST-AI-Engineering/blob/v0.3.3/docs/verification.md).

## Go further

- [Run an offline profile](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Full)
- [Read the decision lines](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Boundary)
- [Choose metrics and handle empty classes](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Metrics)
- [Troubleshoot a failed check](https://github.com/NicolasYusim/TRUST-AI-Engineering/wiki/Troubleshooting)
