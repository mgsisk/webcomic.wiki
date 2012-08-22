Does the current post feature to a specific character?

```php
<?php has_webcomic_character( $term,  $the_post = false )
```

## Examples

```php
<?php
if ( has_webcomic_character( 'zaphod-beeblebrox' ) ) {
	// the current post features a character with the slug 'zaphod-beeblebrox'
}

if ( has_webcomic_character( 'zaphod-beeblebrox', 42 ) ) {
	// the post with an ID of 42 features a character with the slug 'zaphod-beeblebrox'
}
```

## Parameters

- `mixed` **$term** - The name, character ID, slug, or an array of these to check.
- `mixed` **$the_post** - Post object or ID to check for characters.