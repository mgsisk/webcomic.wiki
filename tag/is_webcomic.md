Is the query for any single webcomic?

```php
<?php is_webcomic( $dynamic = false )
```

## Examples

```php
<?php
if ( is_webcomic() ) {
	// this is aany single webcomic page
}

if ( is_webcomic( true ) ) {
	// this is any single webcomic page that has been dynamically requested
}

if ( is_singular( 'webcomic42' ) ) {
	// this is a single webcomic page belonging to collection 42
}
```

## Parameters

- `boolean` **$dynamic** - Check for dynamically-requested webcomics.

## Uses

- [WebcomicTag::is_webcomic](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L153)