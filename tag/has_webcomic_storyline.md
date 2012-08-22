Does the current post belong to a specific storyline?

```php
<?php has_webcomic_storyline( $term,  $the_post = false )
```

## Examples

```php
<?php
if ( has_webcomic_storyline( 'mostly-harmless' ) ) {
	// the current post is part of a storyline with the slug 'mostly-harmless'
}

if ( has_webcomic_storyline( 'mostly-harmless', 42 ) ) {
	// the post with an ID of 42 is part of a storyline with the slug 'mostly-harmless'
}
```

## Parameters

- `mixed` **$term** - The name, storyline ID, slug, or an array of these to check.
- `mixed` **$the_post** - Post object or ID to check for storylines.