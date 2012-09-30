Render hidden transcript form fields.

```php
<?php webcomic_transcript_fields( $transcript = false,  $the_post = false )
```

## Examples

```php
<?php
// render hidden transcript form fields
webcomic_transcript_fields();

// render hidden transcript form fields to update the transcript with an ID of 42
webcomic_transcript_fields( 42 );
```

## Parameters

- `mixed` **$transcript** - The post object or ID to update on submission.
- `mixed` **$the_post** - The post object or ID to submit a transcript for.

## Uses

- [WebcomicTag::webcomic_transcript_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1658)

### Filters

- [[webcomic_transcript_fields|Actions and Filters#string-webcomic_transcript_fields]]