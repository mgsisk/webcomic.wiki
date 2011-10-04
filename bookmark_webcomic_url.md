Retrieves the appropriate URL to bookmark a webcomic post.

## Usage
```php
<?php
bookmark_webcomic_url( [ integer $id = 0 ] );
```

## Parameters

### id

The webcomic post ID to retrieve the bookmark URL for.

## Return

The URL to bookmark the specified webcomic post, like `http://mydomain.com/archive/the-webcomic-post?bookmark_webcomic=42/bookmark/7`. Bookmarks are collection-specific and require [cookies](http://en.wikipedia.org/wiki/HTTP_cookie). 