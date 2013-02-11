Render a formatted webcomic print adjustment.

```php
<?php webcomic_print_adjustment( $type,  $the_post = false )
```

## Examples

```php
<?php
// render the current webcomic's adjustment for a domestic print
webcomic_print_amount( 'domestic' );

// render the original-print shipping adjustment for webcomic 42
webcomic_print_amount( 'original-shipping', 42 );
```

### Shortcode

```bbcode
// render the current webcomic's adjustment for a domestic print
[webcomic_print_amount type="domestic"]

// render the original-print shipping adjustment for webcomic 42
[webcomic_print_amount type="original-shipping" the_post="42"]
```

## Parameters

- `string` **$type** - The adjustment to return, one of 'domestic', 'domestic-price', 'domestic-shipping', 'international', 'international-price', 'international-shipping', 'original', 'original-price', or 'original-shipping'.
- `mixed` **$the_post** - The post object or ID to get print adjustments for.

## Uses

- [WebcomicTag::webcomic_print_adjustment](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1720)

### Filters

- [[webcomic_print_adjustment|Actions and Filters#string-webcomic_print_adjustment]]