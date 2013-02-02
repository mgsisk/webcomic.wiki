Does the current webcomic have any transcripts?

```php
<?php have_webcomic_transcripts( $pending = false,  $language = '',  $the_post = false )
```

## Examples

```php
<?php
if ( have_webcomic_transcripts() ) {
	// the current post has published transcripts
}

if ( have_webcomic_transcripts( true ) ) {
	// the current post has transcripts pending review
}

if ( have_webcomic_transcripts( false, 'en' ) ) {
	// the current post has published transcripts assigned to the language with a slug of 'en'
}

if ( have_webcomic_transcripts( false, '', 42 ) ) {
	// the post with an ID of 42 has published transcripts
}
```

## Parameters

- `boolean` **$pending** - Does the current webcomic have any transcripts pending review?
- `string` **$language** - Language slug to limit any transcripts to.
- `mixed` **$the_post** - Post object or ID to check for transcripts.

## Uses

- [WebcomicTag::have_webcomic_transcripts](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L314)