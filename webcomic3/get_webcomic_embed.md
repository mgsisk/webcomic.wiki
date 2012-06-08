Retrieves embed code for sharing the specified comic.

## Usage

```php
<?php
get_webcomic_embed( [ string $format = 'shtml', string $size = 'small', integer $key = 0, integer $id = 0 ] )
```

## Parameters

### format

The format to return the embed code in. Must be one of `html`, `shtml`, `bbcode`, or `sbbcode`.

### size

The size of the object to share. Must be one of `full`, `large`, `medium`, or `small`.

### key

The file index to return. If specified, only that part of the object will be returned (for comics with multiple attached files).

### id

The post ID to retrieve objects for.

## Return

Shareable embed code, like: `[url=http://mydomain.com/archive/shared-webcomic][img]http://mydomain.com/wp-content/uploads/webcomic/collection/comic-file.jpg[/img][/url]`