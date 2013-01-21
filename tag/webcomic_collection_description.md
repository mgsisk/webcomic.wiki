Render the description for a webcomic collection.

```php
<?php webcomic_collection_description( $collection = '' )
```

## Examples

```php
<?php
// render the description of a webcomic collection on the collection archive page
webcomic_collection_description();

// assign the description of webcomic collection 42 to a variable for later use
$description = WebcomicTag::webcomic_collection_description( 'webcomic42' );
```

### Shortcode

```bbcode
// render the description of a webcomic collection on the collection archive page
[webcomic_collection_description]

// render the description of webcomic collection 42
[webcomic_collection_description collection="webcomic42"]
```

## Parameters

- `string` **$collection** - The collection ID to render a description for.

## Uses

- [WebcomicTag::webcomic_collection_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1172)

### Filters

- [[webcomic_collection_description|Actions and Filters#string-webcomic_collection_description]]