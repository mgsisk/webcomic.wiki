Return a list of webcomic transcript terms.

```php
<?php webcomic_list_transcript_languages( $args = array(),  $the_post = false )
```

Because this function relies on get_terms() to retrieve the term
list the $args parameter accepts any arguments that get_terms()
may accept. Only those get_terms() arguments that differ from
their defaults are detailed here.

### Arguments

- `string` **$id** - Value of the id attribute of the list element.
- `mixed` **$class** - String or array of additional classes for the list element.
- `string` **$before** - Content to display before the output.
- `string` **$after** - Content to display after the output.
- `boolean` **$ordered** - Use `<ol>` instead of `<ul>`.
- `boolean` **$hierarchical** - Whether to indent child terms.
- `boolean` **$hide_empty** - Whether to hide empty terms. Defaults to the opposite of WebcomicTag::webcomic_transcripts_open().
- `string` **$orderby** - What field to sort terms by.
- `object` **$walker** - Custom walker object. Defaults Walker_WebcomicTranscriptTerm_List.
- `integer` **$depth** - How deep the walker should run. Defaults to 0 (all levels). A -1 depth will result in flat output.
- `integer` **$selected** - The ID of the selected term.

## Examples

```php
<?php
// render a list of available transcript languages
webcomic_list_transcript_languages();

// render an ordered list of available transcript languages
webcomic_list_transcript_languages( array( 'ordered' => true ) );
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.
- `mixed` **$the_post** - The post object or ID transcripts should be related to.

## Uses

- [webcomic_transcripts_open](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L3161)
- [WebcomicTag::webcomic_list_transcript_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1961)

### Filters

- [[webcomic_list_transcript_terms|Actions and Filters#string-webcomic_list_transcript_terms]]