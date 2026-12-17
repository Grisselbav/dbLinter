# dbLinter

## Introduction

dbLinter is a suite for checking and improving the quality of database applications.
Quality is assessed using static code analysis and database queries based on a configuration.
A configuration is primarily centrally managed in the [dbLinter Web GUI](https://dblinter.app/).
It contains file patterns, rules, validators, SQL-based tests, parameters, and connect information for read-only database access within checks and tests.

dbLinter targets Oracle AI Database, PostgreSQL and APEXlang.
It reports rule violations, provides quick fixes and formats SQL, PL/SQL, PL/pgSQL, APEXlang and SQL code blocks in Markdown files.

dbLinter is a joint project between United Codes and Grisselbav.
You can get commercial subscription plans through United Codes.
See the [dbLinter product site](https://www.united-codes.com/products/dblinter/) for details.

## Documentation

See [https://grisselbav.github.io/dbLinter/](https://grisselbav.github.io/dbLinter/).

## Releases

Releases of the VS Code extensions are published in the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Grisselbav.dblinter) and the [Open VSX Registry](https://open-vsx.org/extension/Grisselbav/dblinter).

Releases of the CLI and the SonarQube Plugin are published on the [Releases page](https://github.com/Grisselbav/dbLinter/releases) of this repository.
