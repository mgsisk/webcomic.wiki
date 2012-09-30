Render a link to a randomly selected webcomic.

```php
<?php random_webcomic_link( $format = '%link',  $link = '&infin;',  $in_same_term = false,  $excluded_terms = false,  $taxonomy = 'storyline',  $collection = '',  $cache = true )
```

## Examples

```php
<?php
// render a link to a random webcomic
random_webcomic_link();

// render a link to a random webcomic with a small preview
random_webcomic_link( '%link', '%thumbnail' );

// render a link to a random webcomic in the current storylines, excluding the storyline with an ID of 42
random_webcomic_link( '<b>%link</b>', 'Random Comic', true, 42 );

// render a link to a random webcomic with a large preview in collection 42 using a parameterized url
random_webcomic_link( '%link', '%large', false, false, '', 'webcomic42', true );
```

### Shortcode

```bbcode
// render a link to a random webcomic
[random_webcomic_link]

// render a link to a random webcomic with a small preview
[random_webcomic_link link="%thumbnail"]

// render a link to a random webcomic in the current storylines, excluding the storyline with an ID of 42
[random_webcomic_link format="<b>%link</b>" in_same_term="true" excluded_terms="42"]Random Comic[/random_webcomic_link]

// render a link to a random webcomic with a large preview in collection 42 using a parameterized url
[random_webcomic_link collection="webcomic42" cache="false"]%large[/random_webcomic_link]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title, %date, and image size tokens.
- `mixed` **$in_same_term** - Whether the linked webcomic should be in a same term. May also be an array or comma-separated list of inclusive term IDs.
- `mixed` **$excluded_terms** - An array or comma-separated list of excluded term IDs.
- `string` **$taxonomy** - The taxonomy of the terms specified in the $in_same_term and $excluded_terms arguments. The shorthand 'storyline' or 'character' may be used.
- `string` **$collection** - The collection to retrieve from. Used when linking first, last, or random webcomics outside of the loop.
- `boolean` **$cache** - Whether to use a parameterized random webcomic link.

## Uses

- [WebcomicTag::relative_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L671)

### Filters

- [[{$relative}_webcomic_link|Actions and Filters#string-%7B%24relative%7D_webcomic_link]]