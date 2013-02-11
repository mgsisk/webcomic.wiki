Is the query for a webcomic crossover archive page?

```php
<?php is_webcomic_crossover( $collection = '' )
```

## Examples

```php
<?php
if ( is_webcomic_crossover() ) {
	// tis is a webcomic crossover page
}

if ( is_webcomic_character() and is_webcomic_crossover() ) {
	// tis is a webcomic character crossover page
}

if ( is_webcomic_character() and is_webcomic_crossover( 'webcomic42' ) ) {
	// tis is a webcomic character crossover page for crossover appearances in collection 42
}
```

## Parameters

- `string` **$collection** - Collection ID to check for.

## Uses

- [WebcomicTag::is_webcomic_crossover](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L275)