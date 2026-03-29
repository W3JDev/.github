# W3J LLC GitHub Configuration

[![CI - Python](https://img.shields.io/badge/CI-Python-blue)](./workflows/ci-python.yml)
[![CI - TypeScript](https://img.shields.io/badge/CI-TypeScript-blue)](./workflows/ci-typescript.yml)
[![Security Scan](https://img.shields.io/badge/Security-Scanning-green)](./workflows/security-scan.yml)
[![Semantic Release](https://img.shields.io/badge/Release-Semantic-orange)](./workflows/semantic-release.yml)

Centralized GitHub configuration, reusable workflows, and templates for all W3J LLC projects.

## 📁 Repository Structure

```
.
├── workflows/              # Reusable GitHub Actions workflows
│   ├── auto-labeler.yml    # Automatic PR/issue labeling
│   ├── pr-checklist.yml    # PR review checklists
│   ├── stale-manager.yml   # Stale issue/PR management
│   ├── semantic-release.yml # Automated versioning
│   ├── ci-python.yml       # Python CI pipeline
│   ├── ci-typescript.yml   # TypeScript CI pipeline
│   ├── security-scan.yml   # Security scanning (CodeQL, Trivy, etc.)
│   └── health-report.yml   # Repository health metrics
│
├── ISSUE_TEMPLATE/         # Issue templates
│   ├── bug_report.yml      # Bug report form
│   ├── feature_request.yml # Feature request form
│   └── config.yml          # Issue template configuration
│
├── PULL_REQUEST_TEMPLATE.md # PR template
├── CODEOWNERS              # Code review assignments
├── CONTRIBUTING.md         # Contribution guidelines
└── SECURITY.md             # Security policy
```

## 🚀 Using These Workflows

### Reusable Workflows

Call these workflows from your project's workflow:

```yaml
# .github/workflows/ci.yml in your repo
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  python-ci:
    uses: W3JDev/.github/.github/workflows/ci-python.yml@main
    with:
      python-version: '["3.10", "3.11", "3.12"]'
      run-coverage: true
      coverage-threshold: 80
  
  typescript-ci:
    uses: W3JDev/.github/.github/workflows/ci-typescript.yml@main
    with:
      node-version: '["18", "20"]'
      package-manager: 'npm'
```

### Available Workflows

| Workflow | Purpose | Usage |
|----------|---------|-------|
| `ci-python.yml` | Python testing, linting, type checking | `uses: W3JDev/.github/.github/workflows/ci-python.yml@main` |
| `ci-typescript.yml` | Node.js/TypeScript CI | `uses: W3JDev/.github/.github/workflows/ci-typescript.yml@main` |
| `security-scan.yml` | CodeQL, Trivy, secrets scanning | `uses: W3JDev/.github/.github/workflows/security-scan.yml@main` |
| `semantic-release.yml` | Automated versioning | `uses: W3JDev/.github/.github/workflows/semantic-release.yml@main` |
| `auto-labeler.yml` | Auto-label PRs/issues | `uses: W3JDev/.github/.github/workflows/auto-labeler.yml@main` |
| `pr-checklist.yml` | PR review automation | `uses: W3JDev/.github/.github/workflows/pr-checklist.yml@main` |
| `stale-manager.yml` | Stale issue management | `uses: W3JDev/.github/.github/workflows/stale-manager.yml@main` |
| `health-report.yml` | Repository metrics | `uses: W3JDev/.github/.github/workflows/health-report.yml@main` |

## 📋 Issue Templates

This repository provides standardized issue templates:

- 🐛 **Bug Report**: Structured bug reports with environment details
- ✨ **Feature Request**: Feature suggestions with priority and use cases

## 🤝 Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for details on:
- Commit message conventions
- Code style guidelines
- Pull request process

## 🔒 Security

See [SECURITY.md](./SECURITY.md) for:
- Vulnerability reporting procedures
- Supported versions
- Security best practices

## 📄 License

This repository is licensed under the MIT License - see the LICENSE file for details.

---

**W3J LLC** - AI Automation & IT Consulting  
🌐 [w3j.dev](https://w3j.dev) | 🐦 [@w3jdev](https://twitter.com/w3jdev) | 💎 Powered by Luffy
