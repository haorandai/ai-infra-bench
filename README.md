# `fork-ci` — Personal Fork Cloud Rollout Runner Branch

This orphan branch on `haorandai/ai-infra-bench` holds **only** the manual `workflow_dispatch` runner ([`.github/workflows/fork-rollout.yml`](.github/workflows/fork-rollout.yml)) for running Harbor model rollouts on native GitHub `ubuntu-24.04` (`linux/amd64`) runners without using local laptop Docker resources.

- **Upstream sync & PRs**: Keep `main` synced with `ai-infra-bench/ai-infra-bench:main`, and always branch upstream PRs from `origin/main` so `fork-rollout.yml` never enters any upstream PR.
- **Usage**:
  ```bash
  gh workflow run fork-rollout.yml \
    -R haorandai/ai-infra-bench \
    --ref fork-ci \
    -f ref=task/<slug> \
    -f task=<slug> \
    -f model=openai/gpt-6.3-astra \
    -f reasoning_effort=high \
    -f timeout_multiplier=0.20 \
    -f runs=run1,run2
  ```
- **Outputs**: Each parallel run produces a sanitized artifact (`rollout-<task>-<run_tag>-<run_id>`) containing `summary.txt`, `harbor.log`, `hack-screen.json`, `receipt.json`, and the slimmed Harbor job directory (`artifacts/workspace/` stripped).
