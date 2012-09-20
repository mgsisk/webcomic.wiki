# webcomic

Is a compatible version of Webcomic installed?

```php
<?php webcomic( $version = '' )
```

## Examples

```php
<?php
if ( webcomic() ) {
	// the current theme is compatible with this version of Webcomic
}

if ( webcomic( 5 ) ) {
	// Webcomic 5 (or greater) is installed
}
```

## Parameters

- `string` **$version** - Minimum version to check for. Defaults to the active themes version.

## Uses

- [WebcomicTag::webcomic](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L155)