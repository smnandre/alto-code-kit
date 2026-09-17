# Annotating an existing snippet

Use `annotate()` to add syntax annotations without discarding source provenance,
line selections, or custom annotations. Save this script beside `vendor` and run it:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Code\Kit\CodeKit;
use Alto\Code\Snippet\CodeAnnotation;
use Alto\Code\Snippet\CodeSnippet;

$focus = new CodeAnnotation(0, 6, 'focus');
$snippet = CodeSnippet::fromCode('$total = 42;', 'php', 'checkout.php', 12)
    ->selectLines(1)->annotate($focus);
$result = (new CodeKit())->annotate($snippet);
printf("%s:%d selected=%s focus=%s\n", $result->sourceName(), $result->startLine(), $result->isLineSelected(1) ? 'yes' : 'no', in_array($focus, $result->annotations(), true) ? 'yes' : 'no');
echo $result->code(), "\n";
```

Output:

```text
checkout.php:12 selected=yes focus=yes
$total = 42;
```

A snippet with no language is returned unchanged. For a language the parser does
not support, choose a known parser or handle the exception at the integration
boundary. A custom parser must preserve the original bytes; Code Kit rejects a
changed token stream with `LogicException`.

Use [Code Snippet](https://altophp.com/code-snippet/) to select lines, transform
indentation, inspect segments, and export the data. Code Kit adds syntax metadata;
the consuming application chooses its renderer and visual styles.
