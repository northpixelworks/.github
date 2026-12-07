# Reusable AI PR Review Workflow

Shared automatic PR review workflow for `northpixelworks` repositories. Defaults to **Claude** (via your Claude Pro/Max subscription token) and can be switched to `codex`, `gemini`, or `off` at any time.

- Automatically skips **draft PRs**, **fork PRs**, and **bot PRs** (e.g., Dependabot).
- Safely skips with a warning (without failing CI) if the active reviewer's secret isn't set yet.

## Add to any repository

1. Add `.github/workflows/ai-pr-review.yml` to the target repository:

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

2. Set the secret for your active reviewer on that repository:

- **Claude (Pro/Max subscription — default):**
  ```bash
  claude setup-token
  gh secret set CLAUDE_CODE_OAUTH_TOKEN -R northpixelworks/<repo>
  ```
- **Codex (OpenAI API key):**
  ```bash
  gh secret set OPENAI_API_KEY -R northpixelworks/<repo>
  ```
  *(If using a ChatGPT Plus/Pro subscription without API billing, set `AI_REVIEWER=off` and enable the native Codex GitHub App instead.)*
- **Gemini (API key):**
  ```bash
  gh secret set GEMINI_API_KEY -R northpixelworks/<repo>
  ```

## Switching reviewers later

- **Per repo:** set the repository variable `AI_REVIEWER` to `claude`, `codex`, `gemini`, or `off`:
  ```bash
  gh variable set AI_REVIEWER --body "codex" -R northpixelworks/<repo>
  ```
- **Across all repos at once:** in `.github/workflows/ai-pr-review.yml` in this repo, move `|| inputs.reviewer == ''` onto whichever job (`claude-review`, `codex-review`, or `gemini-review`) you want as the new default (every repo without `AI_REVIEWER` set inherits it immediately).

## Optional inputs

In the caller workflow's `with:` block you can also pass:
- `model`: override the model for the active reviewer.
- `extra_instructions`: repository-specific review guidelines.
