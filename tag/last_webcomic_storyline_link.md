Render a link to the last webcomic storyline.

```php
<?php last_webcomic_storyline_link( $format = '%link',  $link = '',  $target = 'archive',  $args = array(),  $collection = '',  $cache = true )
```

## Examples

```php
<?php
// render a link to the archive page for the last storyline
last_webcomic_storyline_link();

// render a link to the last webcomic in the last storyline with a small cover preview
last_webcomic_storyline_link( '%link', '%thumbnail', 'last' );

// render a link to the archive page for the last storyline, even if it doesn't have any webcomics
last_webcomic_storyline_link( '%link', 'Last Arc &gt;&gt;', 'archive', array( 'hide_empty' => false ) );

// render a link to the first page for the last storyline in webcomic 42
last_webcomic_storyline_link( '%link', 'Last Arc &gt;&gt;', 'first', array(), 'webcomic42' );
```

### Shortcode

```bbcode
// render a link to the archive page for the last storyline
[last_webcomic_storyline_link]

// render a link to the last webcomic in the last storyline with a small cover preview
[last_webcomic_storyline_link link="%thumbnail" target="last"]

// render a link to the archive page for the last storyline, even if it doesn't have any webcomics
[last_webcomic_storyline_link args="hide_empty=0"]Last Arc &gt;&gt;[/last_webcomic_storyline_link]

// render a link to the first page for the last storyline in webcomic 42
[last_webcomic_storyline_link link="Last Arc &gt;&gt;" target="first" collection="webcomic42"]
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