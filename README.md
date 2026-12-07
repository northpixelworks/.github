# Reusable AI PR Review Workflow

Shared PR review workflow for `northpixelworks` repositories. Defaults to **Claude** (via your Claude Pro/Max subscription token) and can be switched to `codex`, `gemini`, or `off` at any time.

## Add to any repository

1. Copy this into `.github/workflows/ai-pr-review.yml` in the target repo:

```yaml
name: AI PR Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

concurrency:
  group: ai-pr-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write
  issues: write
  id-token: write

jobs:
  review:
    uses: northpixelworks/.github/.github/workflows/ai-pr-review.yml@main
    with:
      reviewer: ${{ vars.AI_REVIEWER || '' }}
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
```

2. Add your Claude subscription token (one-time per repo):

```bash
claude setup-token
gh secret set CLAUDE_CODE_OAUTH_TOKEN -R northpixelworks/<repo>
```

## Switching reviewers later

- **Per repo:** set a repository variable `AI_REVIEWER` to `claude`, `codex`, `gemini`, or `off`:
  ```bash
  gh variable set AI_REVIEWER --body "codex" -R northpixelworks/<repo>
  ```
- **Across all repos at once:** update the `default:` value of `reviewer` in `.github/workflows/ai-pr-review.yml` in this repo (for repos that don't set `vars.AI_REVIEWER`).
