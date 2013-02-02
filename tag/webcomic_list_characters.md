Render a list of webcomic characters.

```php
<?php webcomic_list_characters( $args = array() )
```

### Arguments

- `string` **$id** - Value of the id attribute of the `<select>` element.
- `mixed` **$class** - String or array of additional classes for the `<select>` element.
- `string` **$before** - Content to display before the output.
- `string` **$after** - Content to display after the output.
- `string` **$sep** - Separator to use between links. An empty value generates an unordered list. Defaults to "\n".
- `boolean` **$hierarchical** - Whether to indent child characters.
- `string` **$collection** - The collection characters must belong to.
- `string` **$orderby** - What field to sort characters by. Defaults to 'term_group'.
- `object` **$walker** - Custom walker object. Defaults Walker_WebcomicTerm_List.
- `string` **$feed** - Text or image URL to use for a character feed link.
- `string` **$feed_type** - The type of feed to link to.
- `integer` **$depth** - How deep the walker should run. Defaults to 0 (all levels). A -1 depth will result in flat output.
- `boolean` **$webcomics** - Whether to display a list of webcomic posts grouped by character. The 'hide_empty' argument is ignored when $webcomics is true.
- `string` **$webcomic_image** - Size of the webcomic image to use for webcomic links.
- `boolean` **$show_count** - Whether to display the total number of webcomics featuring a character.
- `boolean` **$show_description** - Whether to display character descriptions.
- `boolean` **$show_image** - Size of the character cover to use for character links.
- `string` **$target** - The target url for characters, one of 'archive', 'first', 'last', or 'random'. Defaults to 'archive'.
- `integer` **$selected** - The ID of the selected character or webcomic.

## Examples

```php
<?php
// render a list of characters with at least one webcomic in the current collection
webcomic_list_characters();

// render an ordered list of all characters in collection 42 linked to the beginning of each character
webcomic_list_characters( array( 'collection' => 'webcomic42', 'hide_empty' => false, 'target' => 'first', 'ordered' => true ) );

// render a list of published webcomic thumbnails grouped by character in collection 42 with character descriptions
webcomic_list_characters( array( 'collection' => 'webcomic42', 'show_description' => true, 'webcomics' => true, 'webcomic_image' => 'thumbnail' ) );
```

### Shortcode

```bbcode
// render a list of characters with at least one webcomic in the current collection
[webcomic_list_characters]

// render an ordered list of all characters in collection 42 linked to the beginning of each character
[webcomic_list_characters collection="webcomic42" hide_empty="false" target="first" ordered="true"]

// render a list of published webcomic thumbnails grouped by character in collection 42 with character descriptions
[webcomic_list_characters collection="webcomic42" show_description="true" webcomics="true" webcomic_image="thumbnail"]
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L26)
- [WebcomicTag::webcomic_list_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2281)

### Filters

- [[webcomic_list_terms|Actions and Filters#string-webcomic_list_terms]]