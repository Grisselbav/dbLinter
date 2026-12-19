# Contributing to dbLinter

Thank you for helping to improve dbLinter.
This guide explains how to report a bug, propose a feature, and contribute a change.

## Before You Start

dbLinter consists of several components, see the [architecture overview](https://grisselbav.github.io/dbLinter/reference/architecture/).
Only some of them are maintained in this repository:

| Area                                 | Where it lives                                                                    | How to contribute       |
| ------------------------------------ | --------------------------------------------------------------------------------- | ----------------------- |
| Documentation                        | [`docs/`](docs/)                                                                  | Issue and pull request  |
| Agent Skill                          | [`skills/`](skills/)                                                              | Issue and pull request  |
| Rules                                | dbLinter repository, published on the [Static Rule Site](https://dblinter-rules.united-codes.com/) | Issue                   |
| Web GUI                              | [dblinter.app](https://dblinter.app/)                                             | Issue                   |
| Static Rule Site                     | [dblinter-rules.united-codes.com](https://dblinter-rules.united-codes.com/)       | Issue                   |
| CLI                                  | [Releases](https://github.com/Grisselbav/dbLinter/releases)                       | Issue                   |
| VS Code Extension                    | [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Grisselbav.dblinter), [Open VSX](https://open-vsx.org/extension/Grisselbav/dblinter) | Issue                   |
| SonarQube Plugin                     | [Releases](https://github.com/Grisselbav/dbLinter/releases)                       | Issue                   |

For components whose source is not in this repository, a well-described issue is the contribution.
The maintainers implement the change and reference the issue in the release notes.

## Contribution Workflow

1. **Find or open an issue.**
   Search the [existing issues](https://github.com/Grisselbav/dbLinter/issues?q=is%3Aissue) first, including closed ones.
   If none matches, [open a new issue](https://github.com/Grisselbav/dbLinter/issues/new/choose) using the bug report or feature request template.
2. **Agree on the outcome and scope in the issue before you start implementing.**
   This avoids rework for you and gives reviewers a clear basis for reviewing the pull request.
   Wait for a maintainer to confirm the scope, especially for larger changes.
3. **Open a pull request that links the issue.**
   Reference the issue in the PR description, for example `Closes #123`.
   Pull requests without a linked issue will be closed with a pointer to these guidelines.

## Reporting a Bug

Use the **Bug report** template and provide:

- the affected area
- what happened, including the full error message or the reported issue
- what you expected to happen
- the steps to reproduce, ideally with a minimal code example
- the client version (e.g. `dblinter version`), which is the same for the CLI, the VS Code Extension and the SonarQube Plugin
- where relevant, the rule name (e.g. `G-2180`) and the rule parameters with a non-default value

Never include access tokens, passwords, connect strings or other secrets.
Remove confidential code and reduce the example to the minimum that reproduces the problem.

## Proposing a Feature

Use the **Feature request** template and describe:

- the affected area
- the problem or use case you want to solve
- the desired outcome

A proposed solution is welcome, but optional.
Focusing on the problem leaves room to find the best solution together.

If neither template fits, you can open a blank issue.

## Contributing a Change

These steps apply to changes in this repository, i.e. the documentation and the agent skill.

1. Fork the repository and create a branch from `main`.
2. Make your change within the scope agreed in the issue.
3. For documentation changes, build the site locally to validate the links:

   ```sh
   cd docs
   bun install
   bun run build
   ```

   See [`docs/README.md`](docs/README.md) for further commands.
4. Open a pull request against `main` and link the issue.
5. Address the review comments. A maintainer merges the pull request once it is approved.

### Style

- Follow the style of the surrounding text and code.
- Documentation: write one sentence per line. This keeps diffs small and reviews easy.
- Keep a pull request focused on a single issue.

## Licence

dbLinter is distributed under the [End User Licence Agreement](LICENSE.md).
By contributing, you agree that your contribution may be used by Grisselbav GmbH under the terms of this repository.
