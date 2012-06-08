Checks to see if prints are being sold for the specified post.

## Usage

```php
<?php
webcomic_prints_open( [ integer $id = 0, boolean $original = false ] );
```

## Parameters

### id

The webcomic post ID to check if prints are available for.

### original

Checks to see if the *original* print is available when true.

## Return

True if prints are being sold for the specified webcomic post (*and* if the original is still available when `original` is set).