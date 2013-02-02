Is the query for a webcomic-related page?

```php
<?php is_webcomic_page( $the_post = false,  $collection = '' )
```

## Examples

```php
<?php
if ( is_webcomic_page() {
	// this is a webcomic-related page
}

if ( is_webcomic_page( false, 'webcomic42' ) ) {
	// this is a page related to webcomic collection 42
}

if ( is_webcomic_page( 2, 'webcomic42' ) {
	// the page with an ID of 2 is related to webcomic collection 42
}
```

## Parameters

- `mixed` **$the_post** - Post object or ID to check.
- `mixed` **$collection** - Collection ID or an array of these to check.

## Uses

- [WebcomicTag::is_webcomic_page](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L219)