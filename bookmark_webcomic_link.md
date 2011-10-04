Displays a properly formatted bookmark webcomic link for the specified webcomic.

## Usage

```php
<?php
bookmark_webcomic_link( [ string $format = '%link', string $link = '%label', integer $id = 0 ] );
```

## Parameters

### format

The format of the returned link. Should contain the `%link` token, which will be replaced with the actual anchor tag.

### link

What to display for the link text. May contain the `%label` (default), `%title`, `%date`, `%thumb-small-#`, `%thumb-medium-#`, `%thumb-large-#`, and `%thumb-full-#` tokens.

### id
The webcomic post ID that the link will be related to.

## Return

A link to bookmark the specified webcomic post, like <a href="#">Bookmark Webcomic</a>.