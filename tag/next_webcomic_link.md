Render a link to the next chronological webcomic.

```php
<?php next_webcomic_link( $format = '%link',  $link = '&rsaquo;',  $in_same_term = false,  $excluded_terms = false,  $taxonomy = 'storyline' )
```

## Examples

```php
<?php
// render a link to the next webcomic
next_webcomic_link();

// render a link to the next webcomic with a small preview
next_webcomic_link( '%link', '%thumbnail' );

// render a link to the next webcomic in the current storylines, excluding the storyline with an ID of 42
next_webcomic_link( '<b>%link</b>', 'Next &gt;', true, 42 );
```

### Shortcode

```bbcode
// render a link to the next webcomic
[next_webcomic_link]

// render a link to the next webcomic with a small preview
[next_webcomic_link link="%thumbnail"]

// render a link to the next webcomic in the current storylines, excluding the storyline with an ID of 42
[next_webcomic_link format="<b>%link</b>" in_same_term="true" excluded_terms="42"]Next &gt;[/next_webcomic_link]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title, %date, and image size tokens.
- `mixed` **$in_same_term** - Whether the linked webcomic should be in a same term. May also be an array or comma-separated list of inclusive term IDs.
- `mixed` **$excluded_terms** - An array or comma-separated list of excluded term IDs.
- `string` **$taxonomy** - The taxonomy of the terms specified in the $in_same_term and $excluded_terms arguments. The shorthand 'storyline' or 'character' may be used.

## Uses

- [WebcomicTag::relative_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L651)

### Filters

- [[{$relative}_webcomic_link|Actions and Filters#string-%7B%24relative%7D_webcomic_link]]