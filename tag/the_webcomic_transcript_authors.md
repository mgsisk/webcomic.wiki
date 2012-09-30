Render a formatted list of webcomic transcript authors.

```php
<?php the_webcomic_transcript_authors( $post_author = true,  $before = '',  $sep = ', ',  $after = '' )
```

The WordPress-registered post author is not included in the
returned list. Standard WordPress functions like the_author()
should be used to display this information.

## Examples

```php
<?php
// render all authors related to the current transcript
the_webcomic_transcript_authors()

// render all authors except the WordPress registered author
the_webcomic_transcript_authors( false );

// render an ordered list of transcript authors
the_webcomic_transcript_authors( true, '<ul class="webcomic-transcript-authors"><li>', '</li><li>', '</li></ul>' );
```

## Parameters

- `boolean` **$post_author** - Whether to include the WordPress-recognized post author in the list.
- `string` **$before** - Before list.
- `string` **$sep** - Separate items using this.
- `string` **$after** - After list.

## Uses

- [WebcomicTag::get_webcomic_transcript_authors](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1604)

### Filters

- [[the_webcomic_transcript_authors|Actions and Filters#string-the_webcomic_transcript_authors]]