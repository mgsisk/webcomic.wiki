Load the transcripts template file.

```php
<?php webcomic_transcripts_template( $template = '' )
```

## Examples

```php
<?php
// load the standard Webcomic transcripts template
webcomic_transcripts_template();

// load a custom Webcomic transcripts template file
webcomic_transcripts_template( 'webcomic/custom/transcripts.php' );
```

## Parameters

- `string` **$template** - The template file to load.

## Uses

- [WebcomicTag::webcomic_transcripts_template](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1488)