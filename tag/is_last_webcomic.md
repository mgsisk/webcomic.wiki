# is_last_webcomic

Is the query for the last webcomic?

```php
<?php is_last_webcomic( $in_same_term = false,  $excluded_terms = false,  $taxonomy = 'storyline',  $collection = '' )
```

## Examples

```php
<?php
if ( is_last_webcomic() ) {
	// this is the last webcomic in the collection
}

if ( is_last_webcomic( true, 42, 'character' ) ) {
	// This is the last webcomic featuring any similar character, excluding the character with ID 42
}

if ( is_last_webcomic( false, false, '', 'webcomic42' ) ) {
	// this is the last webcomic in collection 42
}
```

## Parameters

- `mixed` **$in_same_term** - Whether the relative webcomic should be in a same term. May also be an array or comma-separated list of inclusive term IDs.
- `mixed` **$excluded_terms** - An array or comma-separated list of excluded term IDs.
- `string` **$taxonomy** - The taxonomy of the terms specified with $in_same_term and $excluded_terms arguments. The shorthand 'storyline' or 'character' may be used.
- `string` **$collection** - The collection to compare from. Used when comparing outside of the loop.

## Uses

- [WebcomicTag::is_relative_webcomic](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L167)