Render a formatted webcomic print amount.

```php
<?php webcomic_print_amount( $type,  $dec = '.',  $sep = ',',  $the_post = false )
```

## Examples

```php
<?php
// render the current webcomic's print amount for a domestic print
webcomic_print_amount( 'domestic' );

// render the original-print shipping amount for webcomic 42 using ',' for the decimal and '.' for the thousands separator
webcomic_print_amount( 'original-shipping', ',', '.', 42 );
```

### Shortcode

```bbcode
// render the current webcomic's print amount for a domestic print
[webcomic_print_amount type="domestic"]

// render the original-print shipping amount for webcomic 42 using ',' for the decimal and '.' for the thousands separator
[webcomic_print_amount type="original-shipping" dec="," sep="." the_post="42"]
```

## Parameters

- `string` **$type** - The amount to return, one of 'domestic', 'domestic-price', 'domestic-shipping', 'international', 'international-price', 'international-shipping', 'original', 'original-price', or 'original-shipping'.
- `string` **$dec** - Decimal point for number_format().
- `string` **$sep** - Thousands separator for number_format().
- `mixed` **$the_post** - The post object or ID to get print amounts for.

## Uses

- [WebcomicTag::webcomic_print_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1331)

### Filters

- [[webcomic_print_amount|Actions and Filters#string-webcomic_print_amount]]