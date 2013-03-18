Render a link to the first webcomic character.

```php
<?php first_webcomic_character_link( $format = '%link',  $link = '',  $target = 'archive',  $args = array(),  $collection = '',  $cache = true )
```

## Examples

```php
<?php
// render a link to the archive page for the first character
first_webcomic_character_link();

// render a link to the first webcomic in the first character with a small cover preview
first_webcomic_character_link( '%link', '%thumbnail', 'first' );

// render a link to the archive page for the first character, even if it doesn't have any webcomics
first_webcomic_character_link( '%link', '&lt;&lt; First Character', 'archive', array( 'hide_empty' => false ) );

// render a link to the last page for the first character in webcomic 42
first_webcomic_character_link( '%link', '&lt;&lt; First Character', 'last', array(), 'webcomic42' );
```

### Shortcode

```bbcode
// render a link to the archive page for the first character
[first_webcomic_character_link]

// render a link to the first webcomic in the first character with a small cover preview
[first_webcomic_character_link link="%thumbnail" target="first"]

// render a link to the archive page for the first character, even if it doesn't have any webcomics
[first_webcomic_character_link link="&lt;&lt; First Character" args="hide_empty=0"]

// render a link to the last page for the first character in webcomic 42
[first_webcomic_character_link link="&lt;&lt; First Character" target="last" collection="webcomic42"]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title and image size tokens.
- `string` **$target** - The target url, one of 'archive', 'first', 'last', or 'random'.
- `array` **$args** - An array of arguments to pass to get_terms().
- `string` **$collection** - Collection ID to retrieve characters from.
- `boolean` **$cache** - Whether to use a parameterized webcomic character link.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::relative_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1216)

### Filters

- [[{$relative}_webcomic_term_link|Actions and Filters#string-%7B%24relative%7D_webcomic_term_link]]