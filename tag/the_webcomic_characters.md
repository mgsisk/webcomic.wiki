Render a formatted list of characters appearing to the current webcomic.

```php
<?php the_webcomic_characters( $before = '',  $sep = ', ',  $after = '',  $target = 'archive',  $image = '',  $crossover = true )
```

## Examples

```php
<?php
// render a comma-separated list of characters appearing in the current webcomic
the_webcomic_characters();

// render an unordered list of characters appearing in the current webcomic
the_webcomic_characters( '<ul><li>', '</li><li>', '</li></ul>' );

// render links to the first appearance of each character appearing in the current webcomic with a small character avatar
the_webcomic_characters( '<div><h2>Characters</h2><figure>', '</figure><figure>', '</figure></div>', 'first', 'thumbnail' );
```

### Shortcode

```bbcode
// render a comma-separated list of characters appearing to the current webcomic
[the_webcomic_characters]

// render an unordered list of characters appearing in the current webcomic
[the_webcomic_characters before="<ul><li>" sep="</li><li>" after="</li></ul>"]

// render links to the first appearance of each character appearing in the current webcomic with a small character avatar
[the_webcomic_characters before="<div><h2>characters</h2><figure>" sep="</figure><figure>" after="</figure></div>" target="first" image="thumbnail"]
```

## Parameters

- `string` **$before** - Before list.
- `string` **$sep** - Separate items using this.
- `string` **$after** - After list.
- `string` **$target** - Where the term links should point to, one of 'archive', 'first', 'last', or 'random'.
- `string` **$image** - Image size to use when displaying term images for links.
- `mixed` **$crossover** - Whether to include crossover characters (true), exclude them (false), or only include them ('only').

## Uses

- [WebcomicTag::get_the_webcomic_term_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1037)

### Filters

- [[webcomic_term_links-webcomic\d+_{$taxonomy}|Actions and Filters#string-webcomic_term_links-webcomic%5Cd%2B_%7B%24taxonomy%7D]]
- [[webcomic_term_links|Actions and Filters#string-webcomic_term_links]]
- [[the_webcomic_term_list|Actions and Filters#string-the_webcomic_term_list]]