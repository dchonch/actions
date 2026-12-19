# actions

Shared reusable GitHub Actions workflows. Update action versions here once — all calling repos pick up the change automatically.

## Workflows

| Workflow | What it runs | Inputs |
|----------|-------------|--------|
| [`security.yml`](.github/workflows/security.yml) | gitleaks (secrets) + trivy (fs scan) | `trivyignore` (bool) |
| [`lint-shell.yml`](.github/workflows/lint-shell.yml) | shellcheck | `path` (string) |
| [`lint-yaml.yml`](.github/workflows/lint-yaml.yml) | yamllint | `config` (string) |
| [`lint-markdown.yml`](.github/workflows/lint-markdown.yml) | markdownlint-cli2 | `glob` (string) |
| [`lint-awesome.yml`](.github/workflows/lint-awesome.yml) | awesome-lint | — |
| [`stale.yml`](.github/workflows/stale.yml) | actions/stale (issues only by default) | `days-before-stale` (number), `days-before-close` (number), `exempt-labels` (string), `include-prs` (bool) |
| [`label.yml`](.github/workflows/label.yml) | actions/labeler | `config` (string), `sync-labels` (bool) |

## Usage

### Security scanning

```yaml
jobs:
  security:
    uses: dchonch/actions/.github/workflows/security.yml@main
    permissions:
      contents: read
      pull-requests: read
```

With a `.trivyignore` file in the calling repo:

```yaml
jobs:
  security:
    uses: dchonch/actions/.github/workflows/security.yml@main
    with:
      trivyignore: true
    permissions:
      contents: read
      pull-requests: read
```

### Shell linting

```yaml
jobs:
  lint-shell:
    uses: dchonch/actions/.github/workflows/lint-shell.yml@main
    with:
      path: scripts/        # optional, defaults to entire repo
    permissions:
      contents: read
```

### YAML linting

```yaml
jobs:
  lint-yaml:
    uses: dchonch/actions/.github/workflows/lint-yaml.yml@main
    with:
      config: .yamllint.yml # optional, defaults to "relaxed"
    permissions:
      contents: read
```

### Markdown linting

```yaml
jobs:
  lint-markdown:
    uses: dchonch/actions/.github/workflows/lint-markdown.yml@main
    with:
      glob: "docs/**/*.md"  # optional, defaults to **/*.md
    permissions:
      contents: read
```

### Awesome list linting

```yaml
jobs:
  lint-awesome:
    uses: dchonch/actions/.github/workflows/lint-awesome.yml@main
    permissions:
      contents: read
```

### Stale issues and pull requests

Flags only issues by default. Pull requests are skipped, because closing a
Renovate or Dependabot PR makes the bot skip that update. Pass
`include-prs: true` to flag PRs too; PRs labelled `pinned`, `security` or
`dependencies` stay exempt.

```yaml
on:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

jobs:
  stale:
    uses: dchonch/actions/.github/workflows/stale.yml@main
    permissions:
      issues: write
      pull-requests: write
```

### Pull request labeling

Needs a labeler config in the calling repo (default `.github/labeler.yml`).

```yaml
on: pull_request_target

jobs:
  label:
    uses: dchonch/actions/.github/workflows/label.yml@main
    permissions:
      contents: read
      pull-requests: write
```

## Updating action versions

Edit the pinned SHAs in `.github/workflows/*.yml` — all callers update on their next run.

Current pins:
- `actions/checkout` — `de0fac2e4500dabe0009e67214ff5f5447ce83dd` (v6)
- `actions/setup-node` — `49933ea5288caeca8642d1e84afbd3f7d6820020` (v4)
- `gitleaks/gitleaks-action` — `dcedce43c6f43de0b836d1fe38946645c9c638dc` (v2)
- `aquasecurity/trivy-action` — `57a97c7e7821a5776cebc9bb87c984fa69cba8f1` (v0.35.0)
