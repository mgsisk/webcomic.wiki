Render a print purchase form.

```php
<?php webcomic_print_form( $type,  $label = '',  $the_post = false )
```

## Examples

```php
<?php
// render a purchase domestic webcomic print form
webcomic_print_form( 'domestic' );

// render a purchase international webcomic print form for webcomic 42
webcomic_print_form( 'international', '', 42 );

// render a shopping cart form with a custom label
webcomic_print_form( 'cart', 'View Your Cart' );
```

### Shortcode

```bbcode
// render a purchase domestic webcomic print form
[webcomic_print_form type="domestic"]

// render a purchase international webcomic print form for webcomic 42
[webcomic_print_form type="international" the_post="42"]

// render a shopping cart form with a custom label
[webcomic_print_form type="cart" label="View Your Cart"]
```

## Parameters

- `string` **$type** - The type of print form, one of 'domestic', 'international', 'original', or 'cart'.
- `string` **$label** - The form submit button label. Accepts %dec, %sep, %total, %price, and %shipping tokens.
- `mixed` **$the_post** - The post object or ID to get print adjustments for.

## Uses

- [WebcomicTag::webcomic_print_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1429)

### Filters

- [[webcomic_print_form|Actions and Filters#string-webcomic_print_form]]