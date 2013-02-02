Return an array of post objects.

```php
<?php get_webcomic_transcripts( $pending = false,  $args = array(),  $the_post = false )
```

## Examples

```php
<?php
// render published transcripts
if ( $transcripts = get_webcomic_transcripts() ) {
	foreach ( $transcripts as $post ) { setup_postdata( $post );
		the_content();
		?>
		<footer><?php the_webcomic_transcript_authors(); ?></footer>
		<?php
	}
	
	wp_reset_postdata();
}

// render transcript forms to update transcripts marked as 'pending review' for the current post
if ( $transcripts = get_webcomic_transcripts( true ) ) {
	foreach ( $transcripts as $transcript ) {
		webcomic_transcript_form( array(), $transcript );
	}
}
```

## Parameters

- `boolean` **$pending** - Whether to retrieve transcripts pending review.
- `array` **$args** - An array of arguments that will be passed to get_children().
- `mixed` **$the_post** - The post object or ID to retrieve transcripts for.

## Uses

- [WebcomicTag::get_webcomic_transcripts](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1592)

### Filters

- [[get_webcomic_transcripts|Actions and Filters#array-get_webcomic_transcripts]]