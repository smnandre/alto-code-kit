# Preserving source context

Choose `snippet($slice)` when the complete source is available. Code Kit asks
Code Highlight to parse that complete input, then projects its annotations onto
the selected range. Choose `annotate($snippet)` when only an excerpt is available;
its own text is the entire parsing context.

```text
Complete source -> syntax annotations -> selected byte range -> CodeSnippet
Standalone text -> syntax annotations -----------------------> CodeSnippet
```

This complete example starts a slice inside a PHP docblock. Save it beside `vendor`
and run it with PHP:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Code\Kit\CodeKit;
use Alto\Code\Slicer\CodeSource;
use Alto\Code\Snippet\CodeSnippet;

$source = CodeSource::fromString("<?php\n/**\n * Explain the method.\n */", 'php');
$kit = new CodeKit();
$contextual = $kit->snippet($source->lines(3, 3));
$standalone = $kit->annotate(CodeSnippet::fromCode($contextual->code(), 'php'));
foreach (['complete source' => $contextual, 'snippet only' => $standalone] as $label => $snippet) {
    $scopes = array_values(array_unique(array_column(array_column($snippet->toArray()['annotations'], 'data'), 'scope')));
    printf("%s: %s\n", $label, implode(', ', $scopes));
}
```

Output:

```text
complete source: comment.docblock
snippet only: operator, constant
```

The standalone fragment lacks `/**`, so its token scopes differ. Passing a
language identifies the parser; it cannot restore missing surrounding syntax.
Prefer a complete `CodeSource` for these excerpts, then dedent the returned snippet
if desired. Annotation ranges move with its text.

If source selection fails, correct the file path, language, or symbol before
calling Code Kit. See [Code Slicer](https://altophp.com/code-slicer/) for selection
and exception contracts. An unknown Highlight parser identifier raises
`LanguageNotFoundException`; use a supported language or keep plain snippet data.
