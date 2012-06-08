Outputs the necessary form fields for the specified type of print form.

## Usage

```php
<?php
purchase_webcomic_fields( string $type = 'domestic'[, integer $id = false ] );
```

## Parameters

### type

The type of form, one of `domestic`, `international`, or `original`.

### id

The webcomic post ID to retrive form fields for.

## Return

Outputs `hidden` form fields necessary for print purchasing via PayPal.