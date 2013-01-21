Render a donation amount.

```php
<?php webcomic_donation_amount( $dec = '.',  $sep = ',',  $collection = '' )
```

## Examples

```php
<?php
// render the current collections donation amount
webcomic_donation_amount();

// render the donation amount for collection 42 using ',' for the decimal and '.' for the thousands separator
webcomic_donation_amount( ',', '.', 'webcomic42' );
```

### Shortcode

```bbcode
// render the current collections donation amount
[webcomic_donation_amount]

// render the donation amount for collection 42 using ',' for the decimal and '.' for the thousands separator
[webcomic_donation_amount dec="," sep="." collection="webcomic42"]
```

## Parameters

- `string` **$dec** - Decimal point for number_format().
- `string` **$sep** - Thousands separator for number_format().
- `string` **$collection** - The collection to render a donation amount for.

## Uses

- [WebcomicTag::webcomic_donation_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1238)

### Filters

- [[webcomic_donation_amount|Actions and Filters#string-webcomic_donation_amount]]