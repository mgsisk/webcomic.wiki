Displays the properly formatted cost of a webcomic print.

## Usage

```php
<?php
the_purchase_webcomic_cost( [ string $cost = 'price', string $type = 'domestic', string $dec = '.', string $sep = ',', integer $id = 0 ] );
```

## Parameters

### cost
The value to return. Must be one of `price`, `collection-price`, `base-price`, `shipping`, `collection-shipping`, or `base-shipping`.

### type
The type of value to return. Must be one of `domestic`, `international`, or `original`.

### dec
Character to use for the decimal place.

### sep
Character to use for hundreds-separator.

### id
The webcomic post ID to return cost information for.

## Return

Displays the cost of a webcomic print for the specified post, like: `$14.99`