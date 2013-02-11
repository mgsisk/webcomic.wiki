Render the webcomic poster on a collection archive page.

```php
<?php webcomic_collection_poster( $size = 'full',  $collection = '' )
```

## Examples

```php
<?php
// render the full size collection poster
webcomic_collection_poster();

// assign the medium size collection poster for collection 42 to a variable for later use
$poster = WebcomicTag::webcomic_collection_image( 'medium', 'webcomic42' );
```

### Shortcode

```bbcode
// render the full size collection poster
[webcomic_collection_poster]

// render the medium size collection poster for collection 42
[webcomic_collection_poster size="medium" collection="webcomic42"]
```

## Parameters

- `string` **$size** - The size of the image to render.
- `string` **$collection** - The collection ID to render an image for.

## Uses

- [WebcomicTag::webcomic_collection_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1502)

### Filters

- [[webcomic_collection_image|Actions and Filters#string-webcomic_collection_image]]