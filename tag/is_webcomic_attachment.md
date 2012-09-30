Is the query for a Webcomic-recognized attachment?

```php
<?php is_webcomic_attachment( $collection = '' )
```

## Examples

```php
<?php
if ( is_webcomic_attachment() ) {
	// this is a Webcomic-recognized attachment
}

if ( is_webcomic_attachment( 'webcomic42' ) ) {
	// this is a webcomic-recognized attachment in collection 42
}
```

## Parameters

- `mixed` **$collection** - Collection ID or an array of these to check.

## Uses

- [WebcomicTag::is_webcomic_attachment](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L203)