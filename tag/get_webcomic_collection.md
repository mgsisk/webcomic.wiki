Return the current collection ID or configuration.

```php
<?php get_webcomic_collection( $config = false )
```

## Examples

```php
<?php
// return the current collection ID (if any)
$collection = get_webcomic_collection();

// Return the current collection configuration in an array
$collection = get_webcomic_collection( true );
```

## Parameters

- `boolean` **$config** - Return the entire configuration for the current collection.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)