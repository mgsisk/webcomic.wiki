Displays a properly formatted link to remove a webcomic bookmark.

## Usage

```php
<?php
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

A link to remove a webcomic bookmark, like <a href="#">Remove</a>.