Render the storyline cover on a storyline archive page.

```php
<?php webcomic_storyline_cover( $size = 'full',  $storyline = 0,  $collection = '' )
```

## Examples

```php
<?php
// render the full size storyline cover
webcomic_storyline_cover();

// assign the medium size storyline cover for for the storyline with an ID of 42 in collection 42 to a variable for later use
$poster = WebcomicTag::webcomic_term_image( medium, '42', 'webcomic42' );
```

### Shortcode

```bbcode
// render the full size storyline cover
[webcomic_storyline_cover]

// render the medium size storyline cover for for the storyline with an ID of 1 in collection 42
[webcomic_storyline_cover size="medium" term="1" collection="webcomic42"]
```

## Parameters

- `string` **$size** - The size of the image to render.
- `integer` **$storyline** - Storyline ID to render the cover for. Will use global term ID by default.
- `string` **$collection** - The collection the storyline belongs to.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_term_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1132)

### Filters

- [[webcomic_term_image|Actions and Filters#string-webcomic_term_image]]