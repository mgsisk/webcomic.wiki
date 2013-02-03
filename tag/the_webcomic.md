Render a webcomic.

```php
<?php the_webcomic( $size = 'full',  $relative = '',  $in_same_term = false,  $excluded_terms = false,  $taxonomy = 'storyline',  $the_post = false )
```

## Examples

```php
<?php
// render webcomic attachments for the current post
the_webcomic();

// render small webcomic attachments for the post with an ID of 42 linked to the first webcomic in the collection
the_webcomic( 'thumbnail', 'first', false, false, '', 42 );

// render large webcomic attachments for the current post linked to the next webcomic in the storyline with an ID of 42
the_webomic( 'large', 'next', 42, false, 'storyline' );
```

### Shortcode

```bbcode
// render webcomic attachments for the current post
[the_webcomic]

// render small webcomic attachments for the post with an ID of 42 linked to the first webcomic in the collection
[the_webcomic size="thumbnail" relative="first" the_post="42"]

// render large webcomic attachments for the current post linked to the next webcomic in the storyline with an ID of 42
[the_webomic size="large" relative="next" in_same_term="42" taxonomy="storyline"]
```

## Parameters

- `string` **$size** - The size attachments should be displayed at. May be any registered size; defaults are 'full', 'large', 'medium', and 'thumbnail'.
- `string` **$relative** - Whether to link the webcomic. May be one of 'self', 'next', 'previous', 'first', 'first-nocache', 'last', 'last-nocache', 'random', or 'random-nocache'..
- `mixed` **$in_same_term** - An array or comma-separated list of inclusive term IDs.
- `mixed` **$excluded_terms** - An array or comma-separated list of excluded term IDs.
- `string` **$taxonomy** - The taxonomy of the terms specified in the $in_same_term and $excluded_terms arguments. The shorthand 'storyline' or 'character' may be used.
- `mixed` **$the_post** - Post ID or object to render webcomics for.

## Uses

- [WebcomicTag::the_webcomic](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L439)

### Filters

- [[the_webcomic|Actions and Filters#string-the_webcomic]]