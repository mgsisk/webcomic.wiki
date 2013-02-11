Render a webcomic transcripts link.

```php
<?php webcomic_transcripts_link( $format = '%link',  $none = '',  $some = '',  $off = '',  $language = false,  $the_post = false )
```

## Examples

```php
<?php
// render a transcripts link
webcomic_transcripts_link();

// render a transcripts link for the language with a slug of 'en'
webcomic_transcripts_link( '%link', '', '', '', 'en' );

// render a transcript lik for webcomic 42 with custom link text
webcomic_transcripts_link( '%link', 'Transcribe Me!', 'Read Transcripts', 'Transcription Disabled', false, 42 );
```

### Shortcode

```bbcode
// render a transcripts link
[webcomic_transcripts_link];

// render a transcripts link for the language with a slug of 'en'
[webcomic_transcripts_link language="en"]

// render a transcript lik for webcomic 42 with custom link text
[webcomic_transcripts_link none="Transcribe Me!" some="Read Transcripts" off="Transcription Disabled" the_post="42"]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$none** - Format string for the link text when no transcripts have been published. Accepts %title and image size tokens.
- `string` **$some** - Format string for the link text when one or more transcripts have been published. Accepts %title and image size tokens.
- `string` **$off** - Format string for the link text when transcription has been disabled. Accepts %title and image size tokens.
- `mixed` **$language** - The term object or ID that transcripts should be limited to.
- `mixed` **$the_post** - The post object or ID to get a transcript link to.

## Uses

- [WebcomicTag::webcomic_transcripts_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1891)

### Filters

- [[webcomic_transcripts_link|Actions and Filters#string-webcomic_transcripts_link]]