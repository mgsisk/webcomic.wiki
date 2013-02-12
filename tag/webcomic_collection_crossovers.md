Return a formatted list of collections the current collection crosses over with.

```php
<?php webcomic_collection_crossovers( $before = '',  $sep = ', ',  $after = '',  $target = 'archive',  $image = '',  $collection = '' )
```

## Examples

```php
<?php
// render a comma-separated list of collections the current collection crosses over with
webcomic_collection_crossovers();

// render an unordered list of collection thumbnail posters linked to the first webcomic that crosses over with the current collection
webcomic_collection_crossovers( '<ul><li>', '</li><li>', '</li></ul>', 'first', 'thumbnail' );

// render an ordered list of collectios collection 42 crosses over with
webcomic_collection_crossovers( '<ol><li>', '</li><li>', '</li></ol>', 'archive', 'webcomic42' );
```

### Shortcode

```bbcode
// render a comma-separated list of collections the current collection crosses over with
[webcomic_collection_crossovers]

// render an unordered list of collection thumbnail posters linked to the first webcomic that crosses over with the current collection
[webcomic_collection_crossovers before="<ul><li>" sep="</li><li>" after="</li></ul>" target="first" image="thumbnail"]

// render an ordered list of collectios collection 42 crosses over with
[webcomic_collection_crossovers before="<ol><li>" sep="</li><li>" after="</li></ol>" collection="webcomic42"]
```

## Parameters

- `string` **$before** - Before list.
- `string` **$sep** - Separate items using this.
- `string` **$after** - After list.
- `string` **$target** - Where the collection links should point to, one of 'archive', 'first', 'last', or 'random'.
- `string` **$image** - Image size to use when displaying crossover collections images for links.
- `string` **$collection** - The collection to retrieve crossovers for.

## Uses

- [WebcomicTag::webcomic_collection_crossovers](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1549)

### Filters

- [[webcomic_collection_crossover_links|Actions and Filters#string-webcomic_collection_crossover_links]]
- [[webcomic_collection_crossovers|Actions and Filters#string-webcomic_collection_crossovers]]