Return hidden print form fields.

```php
<?php webcomic_print_fields( $type,  $the_post = false )
```

## Examples

```php
<?php
// render hidden domestic print form fields for the current webcomic
webcomic_print_fields( 'domestic' );

// render hidden original print form fields for the current webcomic
webcomic_print_fields( 'original' );

// render hidden shopping cart form fields
webcomic_print_fields( 'cart' );
```

## Parameters

- `string` **$type** - The type of form fields to return, one of 'domestic', 'international', 'original', or 'cart'.
- `mixed` **$the_post** - The post object or ID to get print adjustments for.

## Uses

- [WebcomicTag::webcomic_print_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1366)

### Filters

- [[webcomic_print_fields|Actions and Filters#string-webcomic_print_fields]]