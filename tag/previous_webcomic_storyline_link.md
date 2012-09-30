Render a link to the previous webcomic storyline.

```php
<?php previous_webcomic_storyline_link( $format = '%link',  $link = '&lsaquo; %title',  $target = 'archive',  $args = array() )
```

## Examples

```php
<?php
// render a link to the archive page for the previous storyline
previous_webcomic_storyline_link();

// render a link to the first webcomic in the previous storyline with a small cover preview
previous_webcomic_storyline_link( '%link', '%thumbnail', 'first' );

// render a link to the archive page for the previous storyline, even if it doesn't have any webcomics
previous_webcomic_storyline_link( '%link', '&lt; Previous Arc', 'archive', array( 'hide_empty' => false ) );
```

### Shortcode

```bbcode
// render a link to the archive page for the previous storyline
[previous_webcomic_storyline_link]

// render a link to the first webcomic in the previous storyline with a small cover preview
[previous_webcomic_storyline_link link="%thumbnail" target="first"]

// render a link to the archive page for the previous storyline, even if it doesn't have any webcomics
[previous_webcomic_storyline_link args="hide_empty=0"]&lt; Previous Arc[/previous_webcomic_storyline_link]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title and image size tokens.
- `string` **$target** - The target url, one of 'archive', 'first', 'last', or 'random'.
- `array` **$args** - An array of arguments to pass to get_terms().

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::relative_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1034)

### Filters

- [[{$relative}_webcomic_term_link|Actions and Filters#string-%7B%24relative%7D_webcomic_term_link]]