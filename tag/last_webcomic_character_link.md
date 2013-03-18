Render a link to the last webcomic character.

```php
<?php last_webcomic_character_link( $format = '%link',  $link = '',  $target = 'archive',  $args = array(),  $collection = '',  $cache = true )
```

## Examples

```php
<?php
// render a link to the archive page for the last character
last_webcomic_character_link();

// render a link to the last webcomic in the last character with a small cover preview
last_webcomic_character_link( '%link', '%thumbnail', 'last' );

// render a link to the archive page for the last character, even if it doesn't have any webcomics
last_webcomic_character_link( '%link', 'Last Character &gt;&gt;', 'archive', array( 'hide_empty' => false ) );

// render a link to the first page for the last character in webcomic 42
last_webcomic_character_link( '%link', 'Last Character &gt;&gt;', 'first', array(), 'webcomic42' );
```

### Shortcode

```bbcode
// render a link to the archive page for the last character
[last_webcomic_character_link]

// render a link to the last webcomic in the last character with a small cover preview
[last_webcomic_character_link link="%thumbnail" target="last"]

// render a link to the archive page for the last character, even if it doesn't have any webcomics
[last_webcomic_character_link args="hide_empty=0"]Last Character &gt;&gt;[/last_webcomic_character_link]

// render a link to the first page for the last character in webcomic 42
[last_webcomic_character_link link="Last Character &gt;&gt;" target="first" collection="webcomic42"]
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