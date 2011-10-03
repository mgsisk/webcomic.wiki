Retrieves a properly formatted webcomic object for the a specified post or term.

## Usage

```php
<?php
	get_webcomic_object( string $size, string $type[, integer $key = 0, integer $id = 0, string $format = 'html'] );
```
## Parameters

### size
The size of the object. Must be one of 'full', 'large', 'medium', or 'small'.

### type
The type of item to retrieve objects for. Must be one of 'post', 'collection', 'storyline', or 'character'.

### key
The file index to return. If specified, only that part of the object will be returned.

### id
The post or term ID to retrieve objects for. Only required when $type is one of 'collection', 'storyline', or 'character'.

### format
The format webcomic objects should be retrieved in. May be one of 'html', 'shtml', 'bbcode', or 'sbbcode'.

## Return
A properly-formatted string in the specified format. For example, the `html` format will return something like:
```html
<img src="http://yourdomain.com/wp-content/uploads/webcomic/collection/the-file.jpg" alt="Alternate Text" title="Description Text" height="640" width="480">
```