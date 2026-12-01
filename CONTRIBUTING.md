# Contributing to Goose Flock

Thank you for looking at the code. This guide applies to every repository in the goose-flock organisation unless a repository has its own CONTRIBUTING file.

## Before you start

- **Features may be declined: subtraction is the method.** The apps stay small on purpose. A change that removes something, fixes a bug or makes an existing feature clearer is more likely to be accepted than a new feature. If you want to add something, open an idea issue first and wait for a reply before you write code.
- Bugs: search the open issues, then open a bug report with steps to reproduce.
- Security problems: do not open an issue. Follow [SECURITY.md](https://github.com/goose-flock/.github/blob/main/SECURITY.md).
- Billing, subscription and account questions: email hello@gooseapps.eu. Issues are public and we cannot handle payment or account details there.

## Build and test

Each repository's README explains how to install dependencies, build, run the app or package, and run the tests. In general:

1. Fork the repository and create a branch from `main`.
2. Install dependencies with the command in the README (usually `npm ci`).
3. Make your change.
4. Run the type check and the test suite named in the README. Both must pass.

## Pull requests

- **One change per pull request.** A bug fix and a refactor are two pull requests. Small pull requests are reviewed faster.
- **Code changes need tests; documentation-only changes do not.** A bug fix comes with a test that fails without the fix. A behaviour change comes with tests for the new behaviour.
- Describe what changed and why. Link the issue it closes.
- Keep the existing code style. Do not reformat files you did not otherwise change.
- Do not add dependencies without discussing it in the issue first.
- Do not include generated build output, signing keys, API keys or personal data.

A maintainer may ask for changes, or may close a pull request that does not fit the project. That is not a judgement of your work.

## Contributor Licence Agreement (CLA)

Before we can merge your first pull request you need to sign our [Contributor Licence Agreement](https://github.com/goose-flock/.github/blob/main/CLA.md). You sign once, and it applies to all your later contributions to goose-flock repositories.

- When you open your first pull request, a maintainer replies with a link to the CLA. You sign by commenting on the pull request "I have read the CLA and I agree to it", with your full name and, if you contribute for an employer, its name. A maintainer records it. You sign once for all Goose Flock repositories.
- The CLA is a licence, not an assignment: you keep the copyright in your contribution.
- It lets Goose Data SRL, the copyright holder of the projects, sublicense contributions. That is needed to ship the apps through app stores whose terms conflict with copyleft licences, and to add licence permissions such as the one for Google Play client libraries. [CLA.md](https://github.com/goose-flock/.github/blob/main/CLA.md) explains this in plain words.
- Goose Data SRL also promises that if it distributes a project that includes your contribution, your contribution also stays available under the project's licence or another licence approved by the Open Source Initiative.
- If you contribute as part of your job, your employer may need to sign as well. See the note in [CLA.md](https://github.com/goose-flock/.github/blob/main/CLA.md).

## Licences

- Apps: GNU AGPL version 3 only, with an additional permission for Google Play client libraries.
- Shared packages: Apache License 2.0.
- Documentation: CC BY 4.0 in app repositories; in package repositories it is Apache-2.0 together with the code.
- Data and fonts: as listed in each repository's `docs/licences.md` or the Licence section of its README.

By contributing, you agree that your contribution is licensed under the licence that applies to the file you change, as stated in that repository's `docs/licences.md` or README (for files published under CC0-1.0 you dedicate your contribution under CC0-1.0), and under the terms of the CLA.

## Names and icons

The trademarks of Goose Data SRL include the names Repr, Runr, Nibbl, Recpy, Pantri, Goosie, Honk, Goose Flock, Goose Apps, the goose mark and the app icons. They are not covered by the code licences. For the full list, and if you publish a fork, see [TRADEMARKS.md](https://github.com/goose-flock/.github/blob/main/TRADEMARKS.md).

## Support

Goose Data SRL supports the official builds it publishes itself. See [SUPPORT.md](https://github.com/goose-flock/.github/blob/main/SUPPORT.md).

**Self-built and forked builds: community support only.** You are welcome to open issues about them, and other users may help, but we cannot promise answers, fixes or account help for builds we did not publish.

## Conduct

Everyone taking part follows the [Code of Conduct](https://github.com/goose-flock/.github/blob/main/CODE_OF_CONDUCT.md).
