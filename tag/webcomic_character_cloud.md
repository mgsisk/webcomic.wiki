Return a &quot;cloud&quot; of webcomic characters.

```php
<?php webcomic_character_cloud( $args = array() )
```

### Arguments

- `string` **$id** - Value of the id attribute of the wrapping element.
- `mixed` **$class** - String or array of additional classes for the wrapping element.
- `integer` **$smallest** - The smallest font size to display links in.
- `integer` **$largest** - The largest font size to display links in.
- `string` **$unit** - The CSS unit to use for $smallest and $largest.
- `string` **$image** - Size of the character avatar to use for character links. Modified by the number of posts in a given character and the $smallest and $largest values.
- `string` **$before** - Content to display before the output.
- `string` **$after** - Content to display after the output.
- `string` **$sep** - Separator to use between links. An empty value generates an unordered list. Defaults to "\n".
- `string` **$collection** - The collection characters must belong to.
- `string` **$order** - How to order characters. Defaults to 'RAND'.
- `mixed` **$callback** - Callback function to use when building links.
- `boolean` **$show_count** - Whether to display the total number of webcomics featuring a character.
- `string` **$target** - The target url for characters, one of 'archive', 'first', 'last', or 'random'. Defaults to 'archive'.
- `integer` **$selected** - The ID of the current character.

## Examples

```php
<?php
// render a cloud of webcomic characters
webcomic_character_cloud();

// render a list cloud of webcomic characters in collection 42 linked to the beginning of each character
webcomic_character_cloud( array( 'collection' => 'webcomic42', 'target' => 'first', 'sep' => '' ) );

// render a cloud of thumbnail-sized webcomic avatars
webcomic_character_cloud( array( 'image' => 'thumbnail' ) );
```

### Shortcode

```bbcode
// render a cloud of webcomic characters
[webcomic_character_cloud]

// render a list cloud of webcomic characters in collection 42 linked to the beginning of each character
[webcomic_character_cloud collection="webcomic42" target="first" sep=""]

// render a cloud of thumbnail-sized webcomic avatars
[webcomic_character_cloud image="thumbnail"]
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_term_cloud](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2876)

### Filters

- [[webcomic_term_cloud|Actions and Filters#string-webcomic_term_cloud]]