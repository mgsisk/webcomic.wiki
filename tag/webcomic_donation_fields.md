Render hidden donation form fields.

```php
<?php webcomic_donation_fields( $collection = '' )
```

## Examples

```php
<?php
// render hidden donation fields for the current collection
webcomic_donation_fields();

// render hidden donation fields for the collection 42
webcomic_donation_fields( 'webcomic42' );
```

## Parameters

- `string` **$collection** - The collection to render donation fields for.

## Uses

- [WebcomicTag::webcomic_donation_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1272)

### Filters

- [[webcomic_donation_fields|Actions and Filters#string-webcomic_donation_fields]]