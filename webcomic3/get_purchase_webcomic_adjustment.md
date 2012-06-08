Returns information about the specified print cost adjustment.

## Usage

```php
<?php
get_purchase_webcomic_adjustment( string $adjustment = 'collection', string $type = 'domestic'[, integer $id = 0 ] );
```

## Parameters

### adjustment

The adjustment to return, one of `collection-price`, `collection-shipping`, `post-price`, or `post-shipping`.

### type

The type of value to return. Must be one of `domestic`, `international`, or `original`.

### id

The webcomic post ID to return cost information for.

## Return

Returns an array of price adjustment information.