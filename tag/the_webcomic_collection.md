Render a webcomic collection link.

```php
<?php the_webcomic_collection( $format = '%link',  $link = '%title',  $target = 'archive',  $collection = '' )
```

## Examples

```php
<?php
// render a link to the collection archive page for the collection the current webcomic belongs to
the_webcomic_collection();

// render a link to the beginning of collection 42 with a small poster preview
the_webcomic_collection( '%link', '%thumbnail', 'first', 'webcomic42' );
```

### Shortcode

```bbcode
// render a link to the collection archive page for the collection the current webcomic belongs to
[the_webcomic_collection]

// render a link to the beginning of collection 42 with a small poster preview
[the_webcomic_collection target="first" collection="webcomic42"]%thumbnail[/the_webcomic_collection]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title and image size tokens tokens.
- `string` **$target** - Where the collection links should point to; may be one of 'archive', 'first', 'last', or 'random'.
- `string` **$collection** - The collection ID to render a link for.

## Uses

- [WebcomicTag::webcomic_collection_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L821)

### Filters

- [[webcomic_collection_link|Actions and Filters#string-webcomic_collection_link]]