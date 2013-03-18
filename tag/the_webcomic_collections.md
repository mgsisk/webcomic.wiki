Return a formatted list of collections related to the current webcomic.

```php
<?php the_webcomic_collections( $before = '',  $sep = ', ',  $after = '',  $target = 'archive',  $image = '',  $crossover = true )
```

## Examples

```php
<?php
// render a comma-separated list of collections related to the current webcomic
the_webcomic_collections();

// render an unordered list of collections related to the current webcomic
the_webcomic_collections( '<ul><li>', '</li><li>', '</li></ul>' );

// render links to the first webcomic in each collection related to the current webcomic with a small collection poster
the_webcomic_collections( '<div><h2>collections</h2><figure>', '</figure><figure>', '</figure></div>', 'first', 'thumbnail' );
```

### Shortcode

```bbcode
// render a comma-separated list of collections related to the current webcomic
[the_webcomic_collections]

// render an unordered list of collections related to the current webcomic
[the_webcomic_collections before="<ul><li>" sep="</li><li>" after="</li></ul>"]

// render links to the first webcomic in each collection related to the current webcomic with a small collection poster
[the_webcomic_collections before="<div><h2>Storylines</h2><figure>" sep="</figure><figure>" after="</figure></div>" target="first" image="thumbnail"]
```

## Parameters

- `string` **$before** - Before list.
- `string` **$sep** - Separate items using this.
- `string` **$after** - After list.
- `string` **$target** - Where the collections links should point to, one of 'archive', 'first', 'last', or 'random'.
- `string` **$image** - Image size to use when displaying collection images for links.
- `mixed` **$crossover** - Whether to include crossover collections (true), exclude them (false), or include only them ('only').

## Uses

- [WebcomicTag::get_the_webcomic_collection_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L972)

### Filters

- [[webcomic_collection_links|Actions and Filters#string-webcomic_collection_links]]
- [[the_webcomic_collection_list|Actions and Filters#string-the_webcomic_collection_list]]