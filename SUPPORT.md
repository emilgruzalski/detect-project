# Support

## How to file issues and get help

This project uses [GitHub Issues](https://github.com/emilgruzalski/detect-project/issues) to track bugs and feature requests. Please search the existing issues before filing a new one to avoid duplicates. For new issues, use one of the issue forms:

- [Bug report](https://github.com/emilgruzalski/detect-project/issues/new?template=bug_report.yml) — a wrong, missing or unexpected detection result, or the step fails.
- [Feature request](https://github.com/emilgruzalski/detect-project/issues/new?template=feature_request.yml) — a new ecosystem, package manager, version source, input or output.

Before opening an issue, please check:

1. [docs/troubleshooting.md](docs/troubleshooting.md) — it explains how to see where every value came from with step debug logging.
2. The [How detection works](README.md#how-detection-works) section of the README for the order in which sources are read.
3. That you use the [latest release](https://github.com/emilgruzalski/detect-project/releases/latest) — the issue may already be fixed (see the [CHANGELOG](CHANGELOG.md)).

The most helpful bug reports link a **public repository and commit** that reproduces the problem, together with the step's inputs and the debug log.

For **security vulnerabilities**, do not open an issue — follow [SECURITY.md](SECURITY.md).

## Support policy

Detect Project is an independent open-source project maintained in spare time. Support is best-effort through GitHub Issues; there is no commercial support or service-level agreement. It is not an official GitHub product.

Problems with GitHub Actions itself or GitHub-hosted runners belong with [GitHub Support](https://support.github.com/) or the [GitHub Community discussions](https://github.com/orgs/community/discussions/categories/actions).
