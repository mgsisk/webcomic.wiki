Retrieves a properly formatted webcomic object.

## Usage

```php
<?php
	get_the_webcomic_object( string $size[, string $link = '', string $taxonomy = '', mixed $terms = 0, integer $key = 0, integer $id = 0] );
```

### size

The size of the object. Must be one of 'full', 'large', 'medium', or 'small'.

### link

How to link the returned object. May be one of 'random', 'first', 'previous', 'next', 'last', or 'self'.

### taxonomy

A taxonomy to limit the linked webcomics to if $link is not empty.

### terms

A term ID or array of term ID's. Required if `taxonomy` is not empty.

### key

The file index to return. If specified, only that part of the object will be returned.

### id

The post ID to retrieve objects for. Only required when used outside of a WordPress loop.