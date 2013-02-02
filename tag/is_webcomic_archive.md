Is the query for a webcomic archive page?

```php
<?php is_webcomic_archive()
```

## Examples

```php
<?php
if ( is_webcomic_archive() ) {
	// this is a webcomic archive page
}

if ( is_post_type_archive( 'webcomic42' ) ) {
	// this is the archive page for webcomic collection 42
}
```

## Uses

- [WebcomicTag::is_webcomic_archive](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L237)