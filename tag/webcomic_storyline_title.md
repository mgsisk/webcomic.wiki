Render the webcomic storyline title on a storyline archive page.

```php
<?php webcomic_storyline_title( $prefix = '',  $storyline = 0,  $collection = '' )
```

## Examples

```php
<?php
// render the storyline title
webcomic_storyline_title();

// assign the title of the storyline with an id of 42 in the 'webcomic42' collection to a variable for later use
$storyline_title = WebcomicTag::webcomic_term_title( 'Storyline: ', 42, 'webcomic42' );
```

### Shortcode

```bbcode
// render the storyline title
[webcomic_storyline_title]

// render the title of the storyline with an id of 1 in the 'webcomic42' collection with a prefix
[webcomic_storyline_title term="1" collection="webcomic42"]storyline: [/webcomic_storyline_title]
```

## Parameters

- `string` **$prefix** - Content to display before the title.
- `mixed` **$storyline** - Storyline object or ID to render the title for. Will use global term ID by default.
- `string` **$collection** - The collection the storyline belongs to.

## Uses

- [WebcomicTag::webcomic_term_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1077)
- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)

### Filters

- [[webcomic_term_title|Actions and Filters#string-webcomic_term_title]]