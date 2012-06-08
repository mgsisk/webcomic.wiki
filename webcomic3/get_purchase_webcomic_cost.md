Retrieves the specified cost value for a webcomic print.

## Usage

```php
<?php
get_purchase_webcomic_cost( [ string $cost = 'price', string $type = 'domestic', integer $id = 0 ] );
```

## Parameters

### cost

The value to return. Must be one of `price`, `collection-price`, `base-price`, `shipping`, `collection-shipping`, or `base-shipping`.

### type

The type of value to return. Must be one of `domestic`, `international`, or `original`.

### id

The webcomic post ID to return cost information for.

## Return

The cost of a webcomic print for the specified post, like: `14.99`