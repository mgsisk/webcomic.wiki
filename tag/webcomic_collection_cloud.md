Render a &quot;cloud&quot; of webcomic collections.

```php
<?php webcomic_collection_cloud( $args = array() )
```

### Arguments

- `string` **$id** - Value of the id attribute of the wrapping element.
- `mixed` **$class** - String or array of additional classes for the wrapping element.
- `integer` **$smallest** - The smallest font size to display links in.
- `integer` **$largest** - The largest font size to display links in.
- `string` **$unit** - The CSS unit to use for $smallest and $largest.
- `string` **$image** - Size of the collection poster to use for collection links. Modified by the number of posts in a given term and the $smallest and $largest values.
- `string` **$before** - Content to display before the output.
- `string` **$after** - Content to display after the output.
- `string` **$sep** - Separator to use between links. An empty value generates an unordered list. Defaults to "\n".
- `string` **$orderby** - What to sort the collections by. May be one of 'name', 'slug', 'count', or 'updated'. Defaults to collection ID.
- `string` **$order** - How to order collections. Defaults to 'RAND'.
- `mixed` **$callback** - Callback function to use when building links.
- `boolean` **$show_count** - Whether to display the total number of webcomics in a collection.
- `string` **$target** - The target url for collections, one of 'archive', 'first', 'last', or 'random'. Defaults to 'archive'.
- `integer` **$selected** - The ID of the current collection.

## Examples

```php
<?php
// render a cloud of webcomic collections
webcomic_collection_cloud();

// render a list cloud of webcomic collections linked to the beginning of each character
webcomic_collection_cloud( array( 'target' => 'first', 'sep' => '' ) );

// render a cloud of thumbnail-sized webcomic collections
webcomic_collection_cloud( array( 'image' => 'thumbnail' ) );
```

### Shortcode

```bbcode
// render a cloud of webcomic collections
[webcomic_collection_cloud]

// render a list cloud of webcomic collections linked to the beginning of each character
[webcomic_collection_cloud target="first" sep=""]

// render a cloud of thumbnail-sized webcomic collections
[webcomic_collection_cloud image="thumbnail"]
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.

## Uses

- [WebcomicTag::webcomic_collection_cloud](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2608)

### Filters

- [[webcomic_collection_cloud|Actions and Filters#string-webcomic_collection_cloud]]