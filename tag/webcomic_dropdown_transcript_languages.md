Render a `&lt;select&gt;` element of webcomic transcript terms.

```php
<?php webcomic_dropdown_transcript_languages( $args = array(),  $the_post = false )
```

Because this function relies on get_terms() to retrieve the term
list the $args parameter accepts any arguments that get_terms()
may accept. Only those get_terms() arguments that differ from
their defaults are detailed here.

### Arguments

- `string` **$name** - Value for the name attribute of the `<select>` element.
- `string` **$id** - Value of the id attribute of the `<select>` element.
- `mixed` **$class** - String or array of additional classes for the `<select>` element.
- `string` **$before** - Content to display before the output.
- `string` **$after** - Content to display after the output.
- `string` **$show_option_all** - String to display for an "all" `<option>` (value="0").
- `string` **$show_option_none** - String to display for a "none" `<option>` (value="-1").
- `boolean` **$hierarchical** - Whether to indent child terms.
- `boolean` **$hide_empty** - Whether to hide empty terms. Defaults to the opposite of WebcomicTag::webcomic_transcripts_open().
- `boolean` **$hide_if_empty** - Whether to display the `<select>` even if it contains no `<option>'s`.
- `string` **$orderby** - What field to sort terms by.
- `object` **$walker** - Custom walker object. Defaults Walker_WebcomicTerm_Dropdown.
- `integer` **$depth** - How deep the walker should run. Defaults to 0 (all levels). A -1 depth will result in flat output.
- `integer` **$selected** - The ID of the selected term.

## Examples

```php
<?php
// render a dropdown of available transcript languages
webcomic_dropdown_transcript_languages();

// render a dropdown with an "all languages" option
webcomic_dropdown_transcript_languages( array( 'show_option_all' => '- Languages -' ) );
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.
- `mixed` **$the_post** - The post object or ID transcripts should be related to.

## Uses

- [webcomic_transcripts_open](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L3174)
- [WebcomicTag::webcomic_dropdown_transcript_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1894)

### Filters

- [[webcomic_dropdown_transcript_terms|Actions and Filters#string-webcomic_dropdown_transcript_terms]]