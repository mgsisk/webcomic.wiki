Render a `&lt;select&gt;` element for webcomic collections.

```php
<?php webcomic_dropdown_collections( $args = array() )
```

### Arguments

- `string` **$name** - Value for the name attribute of the `<select>` element.
- `string` **$id** - Value of the id attribute of the `<select>` element.
- `mixed` **$class** - String or array of additional classes for the `<select>` element.
- `string` **$show_option_all** - String to display for an "all" `<option>` (value="0").
- `string` **$show_option_none** - String to display for a "none" `<option>` (value="-1").
- `boolean` **$hide_empty** - Whether to hide collections with no readable posts. Defaults to true.
- `boolean` **$hide_if_empty** - Whether to display the `<select>` even if it contains no `<option>'s`.
- `string` **$collection** - Limits output to a single collection. Useful in combination with $webcomics.
- `string` **$orderby** - What to sort the collections by. May be one of 'name', 'slug', 'count', or 'updated'. Defaults to collection ID.
- `string` **$callback** - Custom callback function for generating `<option>'s`. Callback functions should accept three arguments: the collection configuration array, the function arguments array, and the posts array (if any).
- `boolean` **$webcomics** - Whether to display a dropdown of webcomic posts grouped by collection. The 'hide_empty' argument is ignored when $webcomics is true.
- `boolean` **$show_count** - Whether to display the total number of published webcomics in a collection.
- `string` **$target** - The target url for collections, one of 'archive', 'first', 'last', or 'random'. Defaults to 'archive'.
- `string` **$selected** - The ID of the selected collection or webcomic.

## Examples

```php
<?php
// render a dropdown of all webcomic collections with at least one post
webcomic_dropdown_collections();

// render a dropdown of all webcomic collections linked to the beginning of each collection with a default option
webcomic_dropdown_collections( array( 'hide_empty' => false, 'target' => 'first', 'show_option_all' => '- Collections -' ) );

// render a dropdown of published webcomics grouped by collection only for collection 42
webcomic_dropdown_collections( array( 'collection' => 'webcomic42', 'webcomics' => true ) );
```

### Shortcode

```bbcode
// render a dropdown of all webcomic collections with at least one post
[webcomic_dropdown_collections]

// render a dropdown of all webcomic collections linked to the beginning of each collection with a default option
[webcomic_dropdown_collections hide_empty="false" target="first" show_option_all="- Collections -"]

// render a dropdown of published webcomics grouped by collection only for collection 42
[webcomic_dropdown_collections collection="webcomic42" webcomics="true"]
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.

## Uses

- [WebcomicTag::webcomic_dropdown_collections](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2386)

### Filters

- [[webcomic_collection_dropdown_title|Actions and Filters#string-webcomic_collection_dropdown_title]]
- [[webcomic_dropdown_collections|Actions and Filters#string-webcomic_dropdown_collections]]
- [[collection_dropdown_webcomic_title|Actions and Filters#string-collection_dropdown_webcomic_title]]