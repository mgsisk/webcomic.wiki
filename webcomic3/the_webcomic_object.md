Displays a properly formatted webcomic object.

## Usage

```php
<?php
the_webcomic_object( [ string $size = 'full', string $link = '', string $taxonomy = '', mixed $terms = 0, integer $key = 0, integer $id = 0 ] )
```

## Parameters

### size

The size of the object. Must be one of 'full', 'large', 'medium', or 'small'.

### link

How to link the returned object. May be one of `first`, `previous`, `next`, `last`, `random`, or `self`.

### taxonomy

A taxonomy to limit the linked webcomics to if `$link` is specified.

### terms

A term ID or array of term ID's. Required if `$taxonomy` is not false.

### key

The file index to return. If specified, only that part of the object will be returned.

### id

The post ID to retrieve objects for.

## Return

Displays a properly-formatted webcomic object.