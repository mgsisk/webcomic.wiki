Render a crossover collection image.

```php
<?php webcomic_crossover_poster( $size = 'full' )
```

## Examples

```php
<?php
// render the full size crossover collection poster
webcomic_crossover_poster();

// assign the medium size crossover collection poster to a variable for later use
$poster = WebcomicTag::webcomic_crossover_image( 'medium' );
```

### Shortcode

```bbcode
// render the full size crossover collection poster
[webcomic_crossover_poster]

// render the medium size crossover collection poster
[webcomic_crossover_poster size="medium"]
```

## Parameters

- `string` **$size** - The size of the image to return.

## Uses

- [WebcomicTag::webcomic_crossover_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1445)

### Filters

- [[webcomic_crossover_image|Actions and Filters#string-webcomic_crossover_image]]