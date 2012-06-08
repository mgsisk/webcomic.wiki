Displays a complete purchase webcomic print form.

## Usage

```php
<?php
purchase_webcomic_form( string $type = 'domestic'[, string $label = '', integer $id = 0 ] );
```

## Parameters

### type

The type of form to display. Must be one of `domestic`, `international`, or `original`.

### label

The label to use for the form submit button.

### id

The webcomic post ID to display a form for.

## Return

Outputs a complete PayPal print purchase form with submit button.