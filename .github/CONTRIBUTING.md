# Contributing to jm-homebrew-qt-installer

Thanks for your interest in contributing! This project provides a
Homebrew formula for the Qt Installer and its supporting framework. 🎉

---

## Get started

1. Fork & Clone

```bash
  git clone https://github.com/your-username/jm-homebrew-qt-installer.git
  cd jm-homebrew-qt-installer
```

2. Install `pnpm@12.30.1` and `task@3.54.0`.
3. To preview documentation changes locally, run:

```bash
	task docs:dev
```

Use the commands defined in Taskfile.yml. Tasks prefixed with _ are internal and
should not be called directly

## Before opening a pull request

- Run `task lint` and fix any reported issues.
  Use a descriptive branch name, such as `feat/add-installer-check` or `fix/formula-validation`.
- Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages.
  Keep changes focused and explain their purpose in the pull request.

For bugs or feature requests,
[open a GitHub issue](https://github.com/jmuelbert/jm-homebrew-qt-installer/issues).
Include reproduction steps for bugs and the use case for feature requests.

## Project notes

- Documentation is built with Astro and Starlight; English is the primary language.
- Releases are automated when changes are merged into `main`. Use Conventional
  Commits and prefix version tags with `v`.
- Contributions are covered by the [EUPL-1.2](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12).
- Please follow the Contributor [Covenant Code of Conduct](https://www.contributor-covenant.org/version/3/0/code_of_conduct/).

## 🙏 Thank you

Thanks for helping improve the project! 💙
