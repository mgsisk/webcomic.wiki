Render a formatted collection print amount.

```php
<?php webcomic_collection_print_amount( $type,  $dec = '.',  $sep = ',',  $collection = '' )
```

## Examples

```php
<?php
// render the current collection's print amount for a domestic print
webcomic_collection_print_amount( 'domestic' );

// render the original-print shipping amount for collection 42 using ',' for the decimal and '.' for the thousands separator
webcomic_collection_print_amount( 'original-shipping', ',', '.', 'webcomic42' );
```

### Shortcode

```bbcode
// render the current collection's print amount for a domestic print.
[webcomic_collection_print_amount type="domestic"]

// render the original-print shipping amount for collection 42 using ',' for the decimal and '.' for the thousands separator.
[webcomic_collection_print_amount type="original-shipping" dec="," sep="." collection="42"]
```

## Parameters

- `string` **$type** - The amount to render, one of 'domestic', 'domestic-price', 'domestic-shipping', 'international', 'international-price', 'international-shipping', 'original', 'original-price', or 'original-shipping'.
- `string` **$dec** - Decimal point for number_format().
- `string` **$sep** - Thousands separator for number_format().
- `string` **$collection** - Collection ID. Will use Webcomic::$collection by default.

## Uses

- [WebcomicTag::webcomic_collection_print_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1508)

### Filters

- [[webcomic_collection_print_amount|Actions and Filters#string-webcomic_collection_print_amount]]