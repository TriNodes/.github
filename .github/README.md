<p align="center">
  <img src="https://raw.githubusercontent.com/TriNodes/.github/main/assets/banner.png" alt="TriNodes — Innovation That Scales" width="720">
</p>

# 🎛️ TriNodes GitHub Organization Configuration

> The single source of truth for community-health files, engineering standards and reusable CI/CD workflows used across every **TriNodes** repository.

**[Conventional Commits](https://www.conventionalcommits.org)** · **[SemVer](https://semver.org)** · **[Security Policy](https://github.com/TriNodes/.github/blob/main/.github/SECURITY.md)**

---

## 🧭 How this repository reaches the other repositories

Not everything here is applied the same way. GitHub **inherits** some files automatically, everything else is **opt-in** or **reference material**.

```mermaid
flowchart LR
  subgraph ORG["TriNodes/.github (this repository)"]
    A["🏛️ Community health<br/>Code of Conduct · Contributing<br/>Security · Support"]
    B["📝 Issue forms<br/>🔀 Pull request template"]
    C["⚙️ Reusable workflows<br/>ci · lint · test · security<br/>release · deploy · sync-labels · stale"]
    D["🏷️ labels.json"]
    E["📚 Standards · Handbook<br/>Architecture guidelines"]
  end

  subgraph REPO["Any TriNodes repository"]
    R["Repository"]
  end

  A -- "inherited automatically<br/>if the repo has no file of its own" --> R
  B -- "inherited automatically" --> R
  C -- "opt-in: uses: TriNodes/.github/…@main" --> R
  D -- "opt-in: via sync-labels.yml" --> R
  E -. "linked from docs" .-> R
```

| Area | Files | Reaches other repositories… |
|---|---|---|
| 🏛️ Community health | `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md` | **Automatically** (public and private repos) when the repo has no file of its own |
| 📝 Issue forms | `ISSUE_TEMPLATE/` (`bug_report`, `feature_request`, `task`, `question`, `config`) | **Automatically**, as long as the repo has no `ISSUE_TEMPLATE` folder of its own |
| 🔀 Pull request template | `pull_request_template.md` | **Automatically** |
| ⚙️ Reusable workflows | `workflows/*.yml` | **Opt-in** — each repo calls them with `uses:` |
| 🏷️ Labels | `labels.json` | **Opt-in** — through `sync-labels.yml` |
| 📚 Reference docs | `STANDARDS.md`, `HANDBOOK.md`, `ARCHITECTURE_GUIDELINES.md`, `GOVERNANCE.md` | Read on GitHub; linked from the other documents |
| 👥 Code owners | `CODEOWNERS` | **This repository only** — GitHub does not inherit `CODEOWNERS` |
| 🏢 Organization profile | `profile/README.md` | Rendered on [github.com/TriNodes](https://github.com/TriNodes) |

> [!IMPORTANT]
> Workflows placed in this repository do **not** run in other repositories by themselves. A repository only gets them by calling them (see below). The same applies to `labels.json` and `dependabot.yml` — GitHub has no organization-wide default for either.

---

## ⚙️ Reusable workflows

Call them from any repository in the organization. Private repositories can call workflows stored in this public repository.

```yaml
# .github/workflows/ci.yml  (in the consuming repository)
name: CI

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
    paths-ignore:
      - "docs/**"
      - "**/*.md"

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    if: github.event.pull_request.draft == false
    uses: TriNodes/.github/.github/workflows/ci.yml@main
    with:
      node_version: "22"
```

| Workflow | Purpose | Main inputs | Permissions the **caller** must grant |
|---|---|---|---|
| `ci.yml` | Install, optional audit and type-check, lint, test and build (Node.js) | `node_version`, `typecheck`, `audit`, `audit_level`, `env` | `contents: read` |
| `lint.yml` | `npm run lint` | `node_version` | `contents: read` |
| `test.yml` | `npm test` + upload of test results | `node_version` | `contents: read` |
| `security.yml` | CodeQL, dependency review, `npm audit`, OSV, Gitleaks, sensitive-file and workflow-permission scans | `languages`, `advanced_security`, `enable_osv`, `audit_level` | `contents: read`, `actions: read`, `security-events: write`, `issues: write` |
| `release.yml` | Version bump, tag and GitHub Release (`build` and `none` skip publishing) | `bump`, `node_version` | `contents: write` |
| `sync-labels.yml` | Sync `labels.json` and report orphan labels | `report_orphans` | `issues: write` |
| `deploy-staging.yml` | Build a static export and deploy over FTPS | `ftp_dir`, `output_dir`, `build_command`, `protocol` | `contents: read` + `FTP_*` secrets |
| `deploy-production.yml` | Same as staging, behind the `production` environment | same as staging | `contents: read` + `FTP_*` secrets |
| `stale.yml` | Warn, then close inactive issues and PRs | — | `issues: write`, `pull-requests: write` |
| `auto-label.yml` | Label PRs from changed paths (needs `.github/labeler.yml`) | — | `contents: read`, `pull-requests: write` |
| `commitlint.yml` | Validate commits against Conventional Commits | — | `contents: read` |
| `pr-title-lint.yml` | Validate the PR title against Conventional Commits | — | `pull-requests: read` |
| `auto-merge.yml` | Squash-merge PRs labelled `automerge` | — | `contents: write`, `pull-requests: write` |

Workflows that only run **in this repository**: `health-check.yml` (weekly organization audit) and `self-security.yml` (runs `security.yml` against this repo), and `self-sync-labels.yml` (runs `sync-labels.yml` against this repo).

> [!NOTE]
> A called workflow can never receive more permissions than its caller grants. That is why `release.yml`, `security.yml` and others document the permissions the caller must declare.

---

## 🛡️ Security & governance

```mermaid
flowchart LR
  P["Pull request"] --> L["commitlint + PR title lint"]
  P --> CI["ci.yml<br/>build · lint · test"]
  P --> S["security.yml<br/>CodeQL · dependency review<br/>npm audit · OSV · Gitleaks"]
  L --> M{"Checks green<br/>+ CODEOWNERS approval"}
  CI --> M
  S --> M
  M --> MG["Merge to main"]
  MG --> R["release.yml<br/>tag + GitHub Release"]
  R --> D["deploy-staging → deploy-production"]
```

- **Security suite** — see [`security.yml`](workflows/security.yml). CodeQL uploads to *Code scanning*. Dependency review checks changes to dependencies in pull requests and requires the **Dependency graph**. On private repositories, leave `advanced_security: false` on GitHub Free. The remaining checks can run within the organization’s included Actions quota.
- **Label governance** — `sync-labels.yml` keeps every repository aligned with [`labels.json`](labels.json) and opens one (deduplicated) issue when a repository has labels that are not in the catalogue.
- **Workflow governance** — the workflow-permissions scan flags missing `permissions:` blocks and `write-all`, and lists every `contents: write` / `id-token: write` so it can be justified (see [GOVERNANCE](GOVERNANCE.md)).
- **Organization health** — `health-check.yml` audits public repositories weekly and keeps one report issue up to date. Private repository reporting is opt-in.

---

## 🚀 Adopting this in a new repository

1. Create the repository from a TriNodes template (see the [Handbook](HANDBOOK.md)).
2. Add a `ci.yml`, `security.yml` and `sync-labels.yml` caller workflow (snippets above).
3. Add a `.github/dependabot.yml`, monthly and grouped (example below), to save Actions minutes. In public repositories, add a `.github/CODEOWNERS` file listing users or teams with write access.
4. On public repositories, configure branch protection or a ruleset with the checks and reviews your project needs. On private repositories using GitHub Free, work through pull requests by convention and ask reviewers directly.
5. Enable secret scanning and push protection in public repositories. Use the compatible secret checks in `security.yml` for private repositories on Free.

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "monthly"
    groups:
      minor-and-patch:
        update-types: ["minor", "patch"]
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
    groups:
      actions:
        patterns:
          - "*"
```

---

## 🔧 Maintaining this repository

- Every change goes through a pull request reviewed by [CODEOWNERS](CODEOWNERS).
- Consumers reference `@main`, so a merge here changes behaviour everywhere. Prefer small, backward-compatible changes and add new inputs with safe defaults.
- For private auditing, `health-check.yml` needs both `ORG_AUDIT_TOKEN` (read access to Contents, Metadata and Administration for audited repositories and Issues write access for the destination) and `HEALTH_REPORT_REPO` (a private repository in this organization). The workflow verifies the destination before publishing and keeps the private report out of the public job summary.

---

## 📖 Documents

| Document | Description |
|---|---|
| [Developer Handbook](HANDBOOK.md) | From first clone to production release |
| [Contributing](CONTRIBUTING.md) | How to open issues and pull requests |
| [Standards](STANDARDS.md) | Commits, branches, PRs, versions, labels |
| [Architecture Guidelines](ARCHITECTURE_GUIDELINES.md) | Shared engineering principles |
| [Governance](GOVERNANCE.md) | Roles, decisions, release and workflow rules |
| [Security Policy](SECURITY.md) | Private vulnerability reporting |
| [Support](SUPPORT.md) | Where to get help |
| [Code of Conduct](CODE_OF_CONDUCT.md) | Community expectations |
