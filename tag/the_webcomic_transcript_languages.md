Render a formatted list of languages related to the current webcomic transcript.

```php
<?php the_webcomic_transcript_languages( $before = '',  $sep = ', ',  $after = '' )
```

## Examples

```php
<?php
// render any languages associated with the current transcript
the_webcomic_transcript_languages();

// render a list of languages associated with the current transcript
the_webcomic_transcript_languages( '<ul class="webcomic-transcript-languages"><li>', '</li><li>', '</li></ul>' );
```

## Parameters

- `string` **$before** - Before list.
- `string` **$sep** - Separate items using this.
- `string` **$after** - After list.

## Uses

- [WebcomicTag::get_the_webcomic_transcript_term_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1999)

### Filters

- [[the_webcomic_transcript_term_list|Actions and Filters#string-the_webcomic_transcript_term_list]]