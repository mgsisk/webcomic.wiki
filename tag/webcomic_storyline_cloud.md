Return a &quot;cloud&quot; of webcomic storylines.

```php
<?php webcomic_storyline_cloud( $args = array() )
```

### Arguments

- `string` **$id** - Value of the id attribute of the wrapping element.
- `mixed` **$class** - String or array of additional classes for the wrapping element.
- `integer` **$smallest** - The smallest font size to display links in.
- `integer` **$largest** - The largest font size to display links in.
- `string` **$unit** - The CSS unit to use for $smallest and $largest.
- `string` **$image** - Size of the storyline cover to use for storyline links. Modified by the number of posts in a given storyline and the $smallest and $largest values.
- `string` **$before** - Content to display before the output.
- `string` **$after** - Content to display after the output.
- `string` **$sep** - Separator to use between links. An empty value generates an unordered list. Defaults to "\n".
- `string` **$collection** - The collection storylines must belong to.
- `string` **$order** - How to order storylines. Defaults to 'RAND'.
- `mixed` **$callback** - Callback function to use when building links.
- `boolean` **$show_count** - Whether to display the total number of webcomics in a storyline.
- `string` **$target** - The target url for storylines, one of 'archive', 'first', 'last', or 'random'. Defaults to 'archive'.
- `integer` **$selected** - The ID of the current storyline.

## Examples

```php
<?php
// render a cloud of webcomic storylines
webcomic_storyline_cloud();

// render a list cloud of webcomic storylines in collection 42 linked to the beginning of each storyline
webcomic_storyline_cloud( array( 'collection' => 'webcomic42', 'target' => 'first', 'sep' => '' ) );

// render a cloud of thumbnail-sized webcomic storyline covers
webcomic_storyline_cloud( array( 'image' => 'thumbnail' ) );
```

### Shortcode

```bbcode
// render a cloud of webcomic storylines
[webcomic_storyline_cloud]

// render a list cloud of webcomic storylines in collection 42 linked to the beginning of each storyline
[webcomic_storyline_cloud collection="webcomic42" target="first" sep=""]

// render a cloud of thumbnail-sized webcomic storyline covers
[webcomic_storyline_cloud image="thumbnail"]
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_term_cloud](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2876)

### Filters

- [[webcomic_term_cloud|Actions and Filters#string-webcomic_term_cloud]]