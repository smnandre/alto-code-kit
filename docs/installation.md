# Installation

Code Kit requires PHP 8.4 or later and composes Code Highlight, Code Slicer, and
Code Snippet. Code Highlight also requires `mbstring` and `tokenizer`.

## Development checkout

Code Kit and its Slicer/Snippet dependencies currently have no published stable
tags. A plain `composer require alto/code-kit` cannot yet install this development
combination from Packagist. To evaluate the current code in a separate project,
configure the source repositories and explicit development aliases:

```sh
composer config repositories.alto-code-kit vcs https://github.com/altophp/code-kit
composer config repositories.alto-code-slicer vcs https://github.com/altophp/code-slicer
composer config repositories.alto-code-snippet vcs https://github.com/altophp/code-snippet
composer require 'alto/code-kit:dev-main' 'alto/code-slicer:dev-main as 0.7.0' 'alto/code-snippet:dev-main as 0.7.0'
```

These aliases satisfy the current dependency constraints; they do not identify
published 0.7 releases. Keep the generated lock file for reproducible evaluation.
Do not relax stability for unrelated dependencies.

## Load the package

Standalone scripts must load `vendor/autoload.php`. Framework applications often
already load it. Run `composer check-platform-reqs` if Composer rejects a PHP
version or extension, and use [Getting started](getting-started.md) to verify a
complete source-to-snippet result.
