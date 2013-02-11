Render a formatted list of collections the current character crosses over with.

```php
<?php webcomic_character_crossovers( $before = '',  $sep = ', ',  $after = '',  $target = 'archive',  $image = '',  $character,  $taxonomy,  $collection = '' )
```

## Examples

```php
<?php
// render a comma-separated list of collections the current character crosses over with
webcomic_character_crossovers();

// render an unordered list of collection thumbnail posters linked to the first webcomic that crosses over with the current character
webcomic_character_crossovers( '<ul><li>', '</li><li>', '</li></ul>', 'first', 'thumbnail' );

// render an ordered list of collectios the character with an ID of 42 from collection 42 crosses over with
webcomic_character_crossovers( '<ol><li>', '</li><li>', '</li></ol>', 'archive', 42, 'webcomic42' );
```

### Shortcode

```bbcode
// render a comma-separated list of collections the current character crosses over with
[webcomic_character_crossovers]

// render an unordered list of collection thumbnail posters linked to the first webcomic that crosses over with the current character
[webcomic_character_crossovers before="<ul><li>" sep="</li><li>" after="</li></ul>" target="first" image="thumbnail"]

// render an ordered list of collectios the character with an ID of 42 from collection 42 crosses over with
[webcomic_character_crossovers before="<ol><li>" sep="</li><li>" after="</li></ol>" term="42" collection="webcomic42"]
```

## Parameters

- `string` **$before** - Before list.
- `string` **$sep** - Separate items using this.
- `string` **$after** - After list.
- `string` **$target** - Where the term links should point to, one of 'archive', 'first', 'last', or 'random'.
- `string` **$image** - Image size to use when displaying crossover collections images for links.
- `integer` **$character** - character ID to render a crossover list for.
- `mixed` **$taxonomy** - The collection the character belongs to.
- `mixed` **$collection** - 

## Uses

- [WebcomicTag::webcomic_term_crossovers](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1364)

### Filters

- [[webcomic_term_crossover_links|Actions and Filters#string-webcomic_term_crossover_links]]
- [[webcomic_term_crossovers|Actions and Filters#string-webcomic_term_crossovers]]