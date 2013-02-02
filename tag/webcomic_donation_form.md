Render a donation form.

```php
<?php webcomic_donation_form( $label = '',  $collection = '' )
```

## Examples

```php
<?php
// render a donation form for the current collection
webcomic_donation_form();

// render a donation form for collection 42 with a custom label
webcomic_donation_form( 'Support This Webcomic', 'webcomic42' );
```

### Shortcode

```bbcode
// render a donation form for the current collection
[webcomic_donation_form]

// render a donation form for collection 42 with a custom label
[webcomic_donation_form collection="webcomic42"]Support This Webcomic[/webcomic_donation_form]
```

## Parameters

- `string` **$label** - The form submit button label.
- `string` **$collection** - The collection to render a donation form for.

## Uses

- [WebcomicTag::webcomic_donation_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1313)

### Filters

- [[webcomic_donation_form|Actions and Filters#string-webcomic_donation_form]]