<p align="center">
  <img src="https://raw.githubusercontent.com/TriNodes/.github/main/assets/headers/handbook.svg" alt="TriNodes Developer Handbook" width="100%">
</p>

# TriNodes Developer Handbook

Welcome to TriNodes. This handbook provides guidance for contributors, maintainers and collaborators.

```mermaid
flowchart LR
  A["🚀 Get started"] --> B["🌿 Work on a feature"]
  B --> C["🔀 Pull request"]
  C --> D["👥 Review"]
  D --> E["🚢 Merge"]
  E --> F["📦 Release"]
  F --> G["🌐 Deploy<br/>staging → production"]
```

---

## 🚀 Getting started

1. Clone the repository
2. Install dependencies
3. Read the project README
4. Follow [CONTRIBUTING](https://github.com/TriNodes/.github/blob/main/.github/CONTRIBUTING.md)
5. Follow [STANDARDS](https://github.com/TriNodes/.github/blob/main/.github/STANDARDS.md)

---

## 🏗️ Creating a new repository

All new repositories must:

- Use a TriNodes template
- Call the required reusable workflows (CI, security, label sync)
- In public repositories, include a `CODEOWNERS` file listing teams or users with write access
- Include a `.github/dependabot.yml`
- Include documentation (README with setup instructions)
- Have secret scanning, push protection and branch protection enabled, wherever the GitHub plan supports them for that repository (see the [Security Policy](https://github.com/TriNodes/.github/blob/main/.github/SECURITY.md#-security-requirements-for-all-repositories))

See the [README](https://github.com/TriNodes/.github/blob/main/.github/README.md#-adopting-this-in-a-new-repository) for the step-by-step checklist.

---

## 🔧 Working on features

- Create a feature branch
- Follow the commit standards
- Write tests
- Open a pull request
- Request review manually in private repositories on Free. GitHub can request code-owner reviews in public repositories.

---

## 📦 Release process

- Add the `bump:*` label to the pull request
- The release workflow bumps the version, tags it and publishes a GitHub Release with generated notes
- Maintainers approve major and minor releases
- The shared deploy workflows target GitHub environments. On GitHub Free, configure environment secrets and required reviewers in public repositories. For private Free repositories, use a manual dispatch with repository secrets if you need a release gate.

---

## 🔐 Security responsibilities

- Never commit secrets
- Follow the [Security Policy](https://github.com/TriNodes/.github/blob/main/.github/SECURITY.md)
- Report vulnerabilities privately
- Respect the [governance rules](https://github.com/TriNodes/.github/blob/main/.github/GOVERNANCE.md)

---

## 📬 Communication

- Use **issues** for questions, bugs and requests
- Use **pull requests** for changes
- Use **discussions** for ideas (where enabled)
