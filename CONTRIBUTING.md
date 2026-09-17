# Contributing

Discuss changes in an [issue](https://github.com/altophp/code-kit/issues) and submit
focused pull requests with relevant tests and documentation. Use PHP 8.4 or later.
Until sibling dependencies are published, use the explicit development setup in
[Installation](docs/installation.md); when testing a clone, configure equivalent
VCS or local path repositories without committing machine-specific paths.

Run `composer qa` for coding style, static analysis, and tests. `composer cs:fix`
applies style fixes. Examples must show the resulting snippet data and preserve
the distinction between complete-source and excerpt-only parsing.
