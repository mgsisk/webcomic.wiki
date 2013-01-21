Does the current webcomic have any Webcomic-recognized attachments?

```php
<?php has_webcomic_attachments( $the_post = false )
```

## Examples

```php
<?php
if ( has_webcomic_attachments() ) {
	// the current post has webcomic-recognized attachments
}

if ( has_webcomic_attachments( 42 ) ) {
	// the post with an ID of 42 has webcomic-recognized attachments
}
```

## Parameters

- `mixed` **$the_post** - Post object or ID to check.

## Uses

- [WebcomicTag::has_webcomic_attachments](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L302)