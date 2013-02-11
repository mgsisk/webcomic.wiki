Does the current webcomic allow transcribing?

```php
<?php webcomic_transcripts_open( $the_post = false )
```

## Examples

```php
<?php
if ( webcomic_transcripts_open() ) {
	// the current post allows transcribing
}

if ( webcomic_transcripts_open( 42 ) {
	// the post with an ID of 42 allows transcribing
}
```

## Parameters

- `mixed` **$the_post** - Post object or ID to check for transcribing permissions.

## Uses

- [WebcomicTag::webcomic_transcripts_open](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L390)