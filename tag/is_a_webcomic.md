Is the current post a webcomic?

```php
<?php is_a_webcomic( $the_post = false )
```

## Examples

```php
<?php
if ( is_a_webcomic() ) {
	// the current post is a webcomic
}

if ( is_a_webcomic( 42 ) ) {
	// the post with an ID of 42 is a webcomic
}

if ( 'webcomic42' === get_post_type() ) {
	// the current post is a webcomic in collection 42
}
```

## Parameters

- `mixed` **$the_post** - Post object or ID to check.

## Uses

- [WebcomicTag::is_a_webcomic](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L313)