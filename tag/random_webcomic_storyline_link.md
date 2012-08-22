Render a link to a randomly selected webcomic storyline.

```php
<?php random_webcomic_storyline_link( $format = '%link',  $link = '%title',  $target = 'archive',  $args = array(),  $collection = '',  $cache = true )
```

## Examples

```php
<?php
// render a link to the archive page of a random webcomic
random_webcomic_storyline_link();

// render a link to the last webcomic in a random storyline with a small cover preview
random_webcomic_storyline_link( '%link', '%thumbnail', 'last' );

// render a link to the archive page of a random storyline, even if it doesn't have any webcomics
random_webcomic_storyline_link( '%link', 'Random Arc', 'archive', array( 'hide_empty' => false ) );

// render a link to a random page in a random storyline in collection 42
random_webcomic_storyline_link( '%link', 'Random Storyline', 'random', array(), 'webcomic42' );

// render a link to a random webcomic with a large cover in collection 42 using a parameterized url
random_webcomic_storyline_link( '%link', '%large', 'last', array(), 'webcomic42', false );
```

### Shortcode

```bbcode
// render a link to the archive page of a random webcomic
[random_webcomic_storyline_link]

// render a link to the last webcomic in a random storyline with a small cover preview
[random_webcomic_storyline_link link="%thumbnail target="last"]

// render a link to the archive page of a random storyline, even if it doesn't have any webcomics
[random_webcomic_storyline_link args="hide_empty=0"]Random Arc[/random_webcomic_storyline_link]

// render a link to a random page in a random storyline in collection 42
[random_webcomic_storyline_link link="Random Storyline" target="random" collection="webcomic42"]

// render a link to a random webcomic with a large cover in collection 42 using a parameterized url
[random_webcomic_storyline_link link="%large" target="last" collection="webcomic42" cache="false"]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title and image size tokens.
- `string` **$target** - The target url, one of 'archive', 'first', 'last', or 'random'.
- `array` **$args** - An array of arguments to pass to get_terms().
- `string` **$collection** - Collection ID to retrieve storylines from.
- `boolean` **$cache** - Whether to use a parameterized random webcomic storyline link.

## Uses

- [WebcomicTag::relative_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1012)

### Filters

- [[{$relative}_webcomic_term_link|Actions and Filters#string-%7B%24relative%7D_webcomic_term_link]]