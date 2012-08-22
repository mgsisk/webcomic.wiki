Is the query for a webcomic storyline archive page?

```php
<?php is_webcomic_storyline( $storyline = '' )
```

## Examples

```php
<?php
if ( is_webcomic_storyline() ) {
	// this is a webcomic storyline page
}

if ( is_webcomic_storyline( 'mostly-harmless' ) {
	// this is a webcomic storyline page for any storyline in any collection with the slug 'mostly-harmless'
}

if ( is_tax( 'webcomic42_storyline', 'mostly-harmless' ) ) {
	// this is a webcomic storyline page for a storyline in collection 42 with the slug 'mostly-harmless'
}
```

## Parameters

- `mixed` **$storyline** - Term ID, name, slug or an array of term IDs, names, and slugs to check.

## Uses

- [WebcomicTag::is_webcomic_tax](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L233)