Does the current webcomic have prints available?

```php
<?php webcomic_prints_available( $original = false,  $the_post = false )
```

## Examples

```php
<?php
if ( webcomic_prints_available() ) {
	// the current post has prints available
}

if ( webcomic_prints_available( true ) ) {
	// the current post has an original, traditional-media print available
}

if ( webcomic_prints_available( false, 42 ) {
	// the post with an ID of 42 has prints available
}
```

## Parameters

- `boolean` **$original** - Whether an original, traditional-media print is available.
- `mixed` **$the_post** - Post object or ID to check for prints.

## Uses

- [WebcomicTag::webcomic_prints_available](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L342)