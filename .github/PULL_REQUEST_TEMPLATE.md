<!--
Thanks for contributing! Please read CONTRIBUTING.md before opening the pull request.
The title becomes the squash-merge commit message: use Conventional Commits, e.g. "feat(python): ...".
-->

## Description

<!-- What does this change and why? Link the issue it resolves. For new or reordered sources,
     link the documentation or source of the tool / setup-* action that reads them. -->

Fixes #

## Type of change

- [ ] Bug fix (wrong or missing detection)
- [ ] New feature (ecosystem, package manager, version source, input or output)
- [ ] Breaking change (an input or output is renamed or changes meaning)
- [ ] Documentation
- [ ] Dependencies, CI or build

## Checklist

- [ ] `bun run all` passes and the rebuilt `dist/` is committed
- [ ] Tests cover the change (unit test or fixture, and an e2e scenario for new user-visible behaviour)
- [ ] The corpus snapshot is updated (`bun run test:corpus -u`) if detection results changed on purpose
- [ ] `action.yml` and the README tables are updated for new or changed inputs and outputs
- [ ] `CHANGELOG.md` has an entry under `[Unreleased]` for user-visible changes
