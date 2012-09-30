Is the current post a Webcomic-recognized attachment?

```php
<?php is_a_webcomic_attachment( $the_post = false,  $collection = '' )
```

## Examples

```php
<?php
if ( is_a_webcomic_attachment() ) {
	// the current post is a webcomic-recognized attachment
}

if ( is_a_webcomic_attachment( 42 ) ) {
	// the post with an ID of 42 is a webcomic-recognized attachment
}

if ( is_a_webcomic_attachment( 0, 'webcomic42' ) ) {
	// the current post is a webcomic-recognized attachment in collection 42
}
```

## Parameters

- `mixed` **$the_post** - Post object or ID to check.
- `mixed` **$collection** - Collection ID or an array of these to check.

## Uses

- [WebcomicTag::is_a_webcomic_attachment](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L288)