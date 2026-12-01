# Contributing to Detect Project

Thank you for your interest in contributing! This project welcomes contributions and suggestions: bug reports, new detection rules, documentation fixes, tests and code changes alike.

This project has adopted a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold it.

- [Ways to contribute](#ways-to-contribute)
- [Development](#development)
- [Pull requests](#pull-requests)
- [Releasing](#releasing)
- [Licensing](#licensing)

## Ways to contribute

- **Questions and unexpected results** — see [SUPPORT.md](SUPPORT.md) and [docs/troubleshooting.md](docs/troubleshooting.md) first; debug logging shows where every value came from.
- **Wrong or missing detection** — open an issue with the [bug report form](https://github.com/emilgruzalski/detect-project/issues/new?template=bug_report.yml). A link to a public repository (and commit) that reproduces it is the most useful thing you can include. Search the [existing issues](https://github.com/emilgruzalski/detect-project/issues) first.
- **Feature requests** — a new ecosystem, package manager, version source or output: use the [feature request form](https://github.com/emilgruzalski/detect-project/issues/new?template=feature_request.yml) and describe the problem you want to solve.
- **Security vulnerabilities** — **do not open a public issue**. Follow [SECURITY.md](SECURITY.md).
- **Code and documentation** — pull requests are welcome. For anything larger than a small fix (a new language, a new input or output, a change to how the primary language is chosen), please open an issue first so we can agree on the approach before you spend time on it.

## Development

Requires Node.js 24 (`.node-version`) and [Bun](https://bun.sh) (pinned in `packageManager`); scripts run on Node, Bun installs dependencies and runs scripts.

```bash
bun install
bun run typecheck
bun run test          # unit tests (vitest)
bun run package       # bundle src/ into dist/index.js (rollup)
bun run test:e2e      # run the bundled dist/index.js like the runner does
bun run test:corpus   # pinned commits of popular repositories vs. a snapshot (needs network)
bun run all           # typecheck, test, package, test:e2e
bun run local-action  # run the action locally with inputs from .env (see .env.example)
```

- `dist/` is committed — GitHub runs it directly — and CI fails when it is stale, so run `bun run package` before committing source changes.
- The e2e scenarios live in `__tests__/e2e-scenarios.json`, shared by `bun run test:e2e` and the CI matrix.
- The corpus (`__tests__/corpus/corpus.json`) runs weekly, on demand and on pull requests touching `src/`; after a deliberate behaviour change, review the diff and update it with `bun run test:corpus -u`.
- A new language is a `Detector` (`src/types.ts`) registered — at the end, so primary languages never change — in `src/detectors/index.ts`.
- `__tests__/action.test.ts` keeps `action.yml` publishable (description under 125 characters) and in sync with the code and the README.

```
src/
  main.ts          inputs → detection → outputs and job summary
  detect.ts        runs the detectors, picks the primary language
  discover.ts      walks subdirectories for `discover`
  detectors/       one file per ecosystem
  utils/           sources (ordered values + debug log), release tooling, runtime files, fs cache, TOML/INI/XML, globs
__tests__/         vitest suites, fixtures, e2e scenarios, corpus
docs/              user documentation beyond the README
```

### Guidelines

- **Read what the tools read.** A value comes from the file — and in the order — that the ecosystem's own tooling and its `setup-*` action use. Link the tool's documentation or source in the pull request when you add or reorder a source.
- **Every value names its source.** Resolve values with `resolveFirst` from `src/utils/sources.ts`, so `*-source` outputs and the debug log keep saying where a value came from and what was tried before it.
- **No guessing.** When nothing declares a value, the output stays empty; `install-command` is empty when there is no safe default.
- **Outputs are a public API.** Renaming or changing the meaning of an input or output is a breaking change and needs a new major version; adding one is a minor version. Update `action.yml` and the README tables together — `__tests__/action.test.ts` checks they agree.
- **The README is the Marketplace listing** and stays user documentation only; contributor documentation belongs in this file, longer user documentation in `docs/`.
- **Tests come with the change**: a fixture under `__tests__/fixtures/` or an inline project in the language's suite, and an e2e scenario in `__tests__/e2e-scenarios.json` for new user-visible behaviour. A bug fix comes with a test that fails without it.
- **Popular real-world layouts** belong in the corpus (`__tests__/corpus/corpus.json`), pinned to a commit.
- Keep runtime dependencies to a minimum — everything is bundled into `dist/index.js`.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Make your change, with tests and documentation.
3. Add an entry under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md) for anything a user of the action would notice. The changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`).
4. Run `bun run all` and commit the rebuilt `dist/`.
5. Open a pull request and fill in the template. Keep it focused on one change; unrelated refactoring belongs in its own pull request.

Pull requests are squash-merged, so the title becomes the commit message on `main`. Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
feat(python): read the version from hatch-vcs
fix(node): resolve the Yarn version from .yarnrc.yml
docs: troubleshooting for discover in large monorepos
chore(deps-dev): bump rollup to 4.68.3
```

Common types are `feat`, `fix`, `docs`, `test`, `refactor`, `ci` and `chore`. Mark breaking changes with `!` (`feat!: …`) and describe the migration in the pull request.

All checks must pass, and a code owner ([CODEOWNERS](.github/CODEOWNERS)) must approve the change before it is merged.

### Dependency updates

[Dependabot](.github/dependabot.yml) opens weekly pull requests for Bun/npm dependencies (dev dependencies grouped) and GitHub Actions. The maintainer usually bundles them into one pull request with a rebuilt `dist/` and a changelog entry.

## Releasing

1. Bump `version` in `package.json`, add a [CHANGELOG](CHANGELOG.md) entry, run `bun run all` and commit (including `dist/`).
2. Publish a GitHub release with a `vMAJOR.MINOR.PATCH` tag; tick **Publish this Action to the GitHub Marketplace** to update the listing. The listing shows the README of the published release.
3. The [Release workflow](.github/workflows/release.yml) checks that `dist/` is fresh and moves the major tag (`v1`) to the release, so `@v1` users get it. Pre-releases never move a major tag.

## Licensing

This project is licensed under the [Apache License 2.0](LICENSE). Unless you explicitly state otherwise, any contribution you intentionally submit for inclusion in the project is licensed under the same terms, as described in section 5 of the license, without any additional terms or conditions. There is no Contributor License Agreement to sign.
