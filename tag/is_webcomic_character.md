Is the query for a webcomic character archive page?

```php
<?php is_webcomic_character( $character = '' )
```

## Examples

```php
<?php
if ( is_webcomic_character() ) {
	// this is a webcomic character page
}

if ( is_webcomic_character( 'zaphod-beeblebrox' ) {
	// this is a webcomic character page for a character in any collection with the slug 'zaphod-beeblebrox'
}

if ( is_tax( 'webcomic42_character', 'zaphod-beeblebrox' ) ) {
	// this is a webcomic character page for a character in collection 42 with the slug 'zaphod-beeblebrox'
}
```

## Parameters

- `mixed` **$character** - Term ID, name, slug or an array of term IDs, names, and slugs to check.

## Uses

- [WebcomicTag::is_webcomic_tax](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L253)