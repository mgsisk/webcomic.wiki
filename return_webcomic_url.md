Retrieves the appropriate URL to return to a bookmarked webcomic post.

## Usage
```php
<?php
return_webcomic_url( [ integer $id = 0 ] );
```

## Parameters

### id

The webcomic post ID to retrieve the return URL for.

## Return

The URL to return to the bookmarked webcomic post, like `http://mydomain.com/archive/the-webcomic-post?bookmark_webcomic=42/return/7`.