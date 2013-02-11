Render a link to the first webcomic storyline.

```php
<?php first_webcomic_storyline_link( $format = '%link',  $link = '',  $target = 'archive',  $args = array(),  $collection = '',  $cache = true )
```

## Examples

```php
<?php
// render a link to the archive page for the first storyline
first_webcomic_storyline_link();

// render a link to the first webcomic in the first storyline with a small cover preview
first_webcomic_storyline_link( '%link', '%thumbnail', 'first' );

// render a link to the archive page for the first storyline, even if it doesn't have any webcomics
first_webcomic_storyline_link( '%link', '&lt;&lt; First Arc', 'archive', array( 'hide_empty' => false ) );

// render a link to the last page for the first storyline in webcomic 42
first_webcomic_storyline_link( '%link', '&lt;&lt; First Arc', 'last', array(), 'webcomic42' );
```

### Shortcode

```bbcode
// render a link to the archive page for the first storyline
[first_webcomic_storyline_link]

// render a link to the first webcomic in the first storyline with a small cover preview
[first_webcomic_storyline_link link="%thumbnail" target="first"]

// render a link to the archive page for the first storyline, even if it doesn't have any webcomics
[first_webcomic_storyline_link args="hide_empty=0"]&lt;&lt; First Arc[/first_webcomic_storyline_link]

// render a link to the last page for the first storyline in webcomic 42
[first_webcomic_storyline_link link="&lt;&lt; First Arc" target="last" collection="webcomic42"]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title and image size tokens.
- `string` **$target** - The target url, one of 'archive', 'first', 'last', or 'random'.
- `array` **$args** - An array of arguments to pass to get_terms().
- `string` **$collection** - Collection ID to retrieve storylines from.
- `boolean` **$cache** - Whether to use a parameterized webcomic storyline link.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::relative_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1221)

### Filters

- [[{$relative}_webcomic_term_link|Actions and Filters#string-%7B%24relative%7D_webcomic_term_link]]