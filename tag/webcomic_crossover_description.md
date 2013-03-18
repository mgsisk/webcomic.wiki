Render a formatted crossover collection description.

```php
<?php webcomic_crossover_description( $collection )
```

## Examples

```php
<?php
// render the description of a crossover collection
webcomic_crossover_description();

// assign the description of a crossover collection to a variable for later use
$description = WebcomicTag::webcomic_crossover_description( 'webcomic42' );
```

### Shortcode

```bbcode
// render the description of a crossover collection
[webcomic_crossover_description]
```

## Parameters

- `string` **$collection** - The collection to retrieve a description for.

## Uses

- [WebcomicTag::webcomic_crossover_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1413)

### Filters

- [[webcomic_crossover_description|Actions and Filters#string-webcomic_crossover_description]]