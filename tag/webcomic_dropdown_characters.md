Render a `&lt;select&gt;` element for webcomic characters.

```php
<?php webcomic_dropdown_characters( $args = array() )
```

### Arguments

- `string` **$name** - Value for the name attribute of the `<select>` element.
- `string` **$id** - Value of the id attribute of the `<select>` element.
- `mixed` **$class** - String or array of additional classes for the `<select>` element.
- `string` **$show_option_all** - String to display for an "all" `<option>` (value="0").
- `string` **$show_option_none** - String to display for a "none" `<option>` (value="-1").
- `boolean` **$hide_if_empty** - Whether to display the `<select>` even if it contains no `<option>'s`.
- `string` **$collection** - The collection characters must belong to.
- `string` **$orderby** - What field to sort characters by. Defaults to 'name'.
- `object` **$walker** - Custom walker object. Defaults Walker_WebcomicTerm_Dropdown.
- `integer` **$depth** - How deep the walker should run. Defaults to 0 (all levels). A -1 depth will result in flat output.
- `boolean` **$webcomics** - Whether to display a dropdown of webcomic posts grouped by character. The 'hide_empty' argument is ignored when $webcomics is true.
- `boolean` **$show_count** - Whether to display the total number of webcomics featuring a character.
- `string` **$target** - The target url for characters, one of 'archive', 'first', 'last', or 'random'. Defaults to 'archive'.
- `integer` **$selected** - The ID of the selected character or webcomic.

## Examples

```php
<?php
// render a dropdown of characters featured in at least one webcomic of the current collection
webcomic_dropdown_characters();

// render a dropdown of all characters in collection 42 linked to the beginning of each character with a default option
webcomic_dropdown_characters( array( 'collection' => 'webcomic42', 'hide_empty' => false, 'target' => 'first', 'show_option_all' => '- Characters -' ) );

// render a dropdown of published webcomics grouped by character in collection 42
webcomic_dropdown_characters( array( 'collection' => 'webcomic42', 'show_option_all' => '- Comics by Character -', 'webcomics' => true ) );
```

### Shortcode

```bbcode
// render a dropdown of characters featured in at least one webcomic of the current collection
[webcomic_dropdown_characters]

// render a dropdown of all characters in collection 42 linked to the beginning of each character with a default option
[webcomic_dropdown_characters collection="webcomic42" hide_empty="false" target="first" show_option_all="- Characters -"]

// render a dropdown of published webcomics grouped by character in collection 42
[webcomic_dropdown_characters collection="webcomic42" show_option_all="- Comics by Character -" webcomics="true"]
```

## Parameters

- `array` **$args** - Array of arguments. See the WebcomicTag::webcomic_dropdown_terms() function description for detailed information.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L26)
- [WebcomicTag::webcomic_dropdown_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2059)

### Filters

- [[webcomic_dropdown_terms|Actions and Filters#string-webcomic_dropdown_terms]]