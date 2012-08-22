Return all collection ID's or configurations.

```php
<?php get_webcomic_collections( $config = false )
```

## Examples

```php
<?php
// return an array of all collection ID's
$collections = get_webcomic_collections();

// Return an array of all collection configurations
$collections = get_webcomic_collections( true );
```

## Parameters

- `boolean` **$config** - Return the entire configuration for all collections.

## Uses

- [WebcomicTag::get_webcomic_collections](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L35)