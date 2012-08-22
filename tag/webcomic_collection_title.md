Render the webcomic collection title on a collection archive page.

```php
<?php webcomic_collection_title( $prefix = '',  $collection = '' )
```

## Examples

```php
<?php
// render the collection title
webcomic_collection_title();

// assign the collection title to a variable for later use
$collection_title = WebcomicTag::webcomic_collection_title( 'Collection: ', false );
```

### Shortcode

```bbcode
// render the collection title
[webecomic_collection_title]

// render the collection title for collection 42 with a prefix
[webecomic_collection_title collection="webcomic42" prefix="Collection: "]
```

## Parameters

- `string` **$prefix** - Content to display before the title.
- `string` **$collection** - Collection ID to render a title for.