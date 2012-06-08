Verifies whether the current user can access webcomic content.

## Usage

```php
<?php
webcomic_verify( [ string $type = '', integer $id = 0 ] );
```

## Parameters

### type

One of `age` (verify that the user is old enough to view the content) or `restrict` (verify that the user is logged in, ignore age).

### id

The ID of the webcomic post to check verification information for.

## Return

True if:

1. `type` is `age` and
2. Age verification is turned on and
3. The minimum required age for the current collection is greater than the minimum verification age and
4. The age of the current user is greater or equal to the current minimum verification age for the collection.

Will also return true if:

1. `type` is `restrict` and
2. The current collection is restricted and
3. The current user is logged in.

Otherwise, returns false.