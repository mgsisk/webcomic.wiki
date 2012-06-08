Returns a properly-formatted Webcomic age verification form.

## Usage

```php
<?php
webcomic_verify_form( [ string $label = '' ] );
```

## Parameters

### label

The label to use for the form submit button.

## Return

Complete HTML required for the age verification form. This HTML can be modified using the `webcomic_get_verify_form` filter.