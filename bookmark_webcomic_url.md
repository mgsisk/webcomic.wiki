Displays a properly formatted link to bookmark, return to, ore remove a bookmarked webcomic.

## Usage

```php
<?php
bookmark_webcomic_link( [ string $format = '%link', string $link = '%label', integer $id = 0 ] );
return_webcomic_link( [ string $format = '%link', string $link = '%label', integer $id = 0 ] );
remove_webcomic_link( [ string $format = '%link', string $link = '%label', integer $id = 0 ] );
```

## Parameters

### format

The format of the returned link. Should contain the `%link` token, which will be replaced with the actual anchor tag.

### link

What to display for the link text. May contain the `%label` (default), `%title`, `%date`, `%thumb-small-#`, `%thumb-medium-#`, `%thumb-large-#`, and `%thumb-full-#` tokens.

### id
The webcomic post ID that the link will be related to.

## Return

A link to return to bookmark a comic (requires Cookies), return to a bookmarked webcomic, or remove a webcomic bookmark. Bookmarks are collection-specific.