Render a crossover collection title.

```php
<?php webcomic_crossover_title( $prefix = '' )
```

## Examples

```php
<?php
// render the crossover collection title
webcomic_crossover_title();

// assign the crossover collection title to a variable for later use
$crossover_title = WebcomicTag::webcomic_crossover_title( 'Crossover With: ' );
```

### Shortcode

```bbcode
// render the crossover collection title
[webecomic_crossover_title]

// render the crossover collection title with a prefix
[webecomic_collection_title prefix="Crossover With: "]
```

## Parameters

- `string` **$prefix** - Content to display before the title.

## Uses

- [WebcomicTag::webcomic_crossover_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1413)

### Filters

- [[webcomic_crossover_description|Actions and Filters#string-webcomic_crossover_description]]