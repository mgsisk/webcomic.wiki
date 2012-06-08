Retrieves the appropriate URL to save, return to, or remove a bookmarked webcomic post.

## Usage
```php
<?php
bookmark_webcomic_url( [ integer $id = 0 ] );
return_webcomic_url( [ integer $id = 0 ] );
remove_webcomic_url( [ integer $id = 0 ] );
```

## Parameters

### id

The webcomic post ID to return a URL for.

## Return

The URL to bookmark, return to, or remove the bookmarked webcomic post, like `http://mydomain.com/archive/the-webcomic-post?bookmark_webcomic=42/return/7`.