# Getting started

After [installation](installation.md), save this as `snippet.php` beside `vendor`
and run `php snippet.php`. The input is included; no external source file is needed.

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Code\Kit\CodeKit;
use Alto\Code\Slicer\CodeSource;

$code = <<<'PHP'
<?php
$total = 42;
return $total;
PHP;
$source = CodeSource::fromString($code, 'php', 'checkout.php');
$snippet = (new CodeKit())->snippet($source->lines(2, 2));
printf("%s:%d\n", $snippet->sourceName(), $snippet->startLine());
echo $snippet->code(), "\n";
foreach ($snippet->annotations() as $annotation) {
    printf("%s => %s/%s\n", substr($snippet->code(), $annotation->offset, $annotation->length), $annotation->data['scope'], $annotation->data['tokenType']);
}
```

Output:

```text
checkout.php:2
$total = 42;
$total => variable/unknown
= => operator/unknown
42 => number/unknown
; => punctuation/unknown
```

The result retains the source name and original line number. Its annotations
carry semantic scope and token type data; they do not render HTML.
See [Source context](composition/index.md) for a slice that starts inside a comment.
