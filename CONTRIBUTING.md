# Contributing to web-scraping-php

Thank you for your interest in contributing! This document outlines the process for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Report Bugs](#how-to-report-bugs)
- [How to Request Features](#how-to-request-features)
- [How to Submit a Pull Request](#how-to-submit-a-pull-request)
- [Development Setup](#development-setup)
- [Code Style & Standards](#code-style--standards)
- [Review Process](#review-process)
- [AI Attribution Rule](#ai-attribution-rule)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to security@rasimaghayev.com.

## How to Report Bugs

Before reporting a bug, please check the [issue tracker](https://github.com/RasimAghayev/web-scraping-php/issues) to see if it has already been reported.

If not, create a new issue using the **Bug Report** template. Include:

- **Environment**: Docker image tag, stack versions (from `docker compose config`)
- **Steps to Reproduce**: Minimal, complete, and verifiable
- **Expected vs Actual Behavior**: Clear description
- **Evidence**: Logs, screenshots, redacted error output
- **Severity**: Critical / High / Medium / Low

## How to Request Features

Feature requests are welcome! Create an issue using the **Feature Request** template. Include:

- **Problem Statement**: What problem does this solve?
- **Proposed Solution**: How should it work?
- **Alternatives Considered**: Other approaches you've thought of
- **Acceptance Criteria**: How do we know it's done?

## How to Submit a Pull Request

### Branch Naming

All feature/fix branches must follow the pattern:

```
<type>/<issue>-<slug>
```

Examples:
- `feat/12-router-groups`
- `fix/34-request-body-parsing`
- `docs/56-readme-usage`

`<type>` is one of feat, fix, chore, docs, refactor, test, ci, perf, build, style, security or sync. `<issue>` is the issue number.

Branches are cut from `test` (the integration branch).

### Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `build`, `ci`, `docs`, `chore`, `revert`

Use `!` or `BREAKING CHANGE:` for breaking changes.

**One logical change per commit.** No "wip" or "fixup" commits in final history.

### Verification Requirements

**Before opening a PR, you must run locally and pass:**

```bash
docker run --rm -v "$PWD":/app -w /app composer:2 sh -c 'composer install && vendor/bin/phpstan analyse && vendor/bin/phpunit'
```

This runs: the dependency install, PHPStan and the PHPUnit suite in a container. **Never use `--no-verify`**.

### PR Checklist

- [ ] Description explains *what* and *why*
- [ ] Related issue linked (e.g., `Closes #123`)
- [ ] Change type identified (`feat`/`fix`/`refactor`/...)
- [ ] Verification command + exit code provided
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Risk/rollback plan described
- [ ] No AI attribution in commits, PR title, or description

### PR Title

The PR title **must** be a Conventional Commit title:

```
feat(auth): add JWT token refresh endpoint
```

## Development Setup

### Prerequisites

- Docker 24+ and Docker Compose v2+
- GNU Make 3.81+ (`winget install GnuWin32.Make` on Windows)
- Git

### Workflow

```bash
# 1. Fork and clone your fork
git clone https://github.com/YOUR_USERNAME/web-scraping-php.git
cd web-scraping-php

# 2. Create feature branch from 'test'
git fetch origin
git checkout test
git checkout -b <type>/<issue>-<slug>

# 3. Install dependencies in a container
docker run --rm -v "$PWD":/app -w /app composer:2 install

# 4. Verify before commit
docker run --rm -v "$PWD":/app -w /app composer:2 sh -c 'composer install && vendor/bin/phpstan analyse && vendor/bin/phpunit'

# 5. Commit (Conventional Commits)
git add .
git commit -m "feat(scope): description"

# 6. Push and open PR to 'test'
git push origin <type>/<issue>-<slug>
# Open PR via GitHub UI or: gh pr create --base test
```

### Code is Written Only in Worktrees

When working via the orchestration system, code is written only inside:
```
projects/worktrees/web-scraping-php/
```

## Code Style & Standards

- **PHP**: see `composer.json` for the supported versions
- **Static analysis**: `vendor/bin/phpstan analyse` must pass (baseline in `phpstan-baseline.neon`)
- **Tests**: `vendor/bin/phpunit` must pass
- **No Dead Code**: Remove unused code after each upgrade

## Review Process

1. **One PR per phase per repo** — each phase produces one PR
2. **Maintainers merge after CI is green** on both GitHub and GitLab
3. **Required checks**: build, lint, test, security scan, dependency audit
4. **Branch protection**: No direct pushes to `test`, `preview`, `main`
5. **Conflict resolution**: If `test` has conflicts, create new branch off `test`, resolve, new PR to `test`

## AI Attribution Rule

**No AI attribution ever.** No co-author trailers, no "generated by AI" markers, no session references in:

- Commit messages
- PR titles
- PR descriptions
- PR/issue comments

Authorship is RasimAghayev's alone. If tooling adds such trailers, strip them before commit (amend locally before push).

## License

By contributing, you agree that your contributions will be licensed under the project's MIT License.
