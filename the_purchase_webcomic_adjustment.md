Displays a properly formatted webcomic print adjustment value.

## Usage

```php
<?php
the_purchase_webcomic_adjustment( string $adjustment = 'collection', string $type = 'domestic'[, string $dec = '.', string $sep = ',', integer $id = 0 ] );
```

## Parameters

### adjustment

The value to return. Must be one of `price`, `collection-price`, `collection-shipping`, `post-price`, or `post-shipping`.

### type

The type of value to return. Must be one of `domestic`, `international`, or `original`.

### dec

Character to use for the decimal place.

### sep

Character to use for hundreds-separator.

### id

The webcomic post ID to return cost information for.

## Return

Displays the cost adjustment of a webcomic print for the specified post, like: `-20%`