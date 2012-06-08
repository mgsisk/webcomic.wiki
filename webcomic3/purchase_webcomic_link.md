Displays a properly formatted purchase webcomic print link for the specified webcomic.

## Usage

```php
<?php
purchase_webcomic_link( [ string $format = '%link', string $link = '%label', integer $id = 0 ] );
```

## Parameters

### format

The format of the returned link. Should contain the `%link` token, which will be replaced with the actual anchor tag.

### link

What to display for the link text. May contain the `%label` (default), `%title`, `%date`, `%thumb-small-#`, `%thumb-medium-#`, `%thumb-large-#`, and `%thumb-full-#` tokens.

### id
The webcomic post ID that the link will be related to.

## Return

A link to the purchase webcomic page for the specified post, like <a href="#">Purchase Webcomic</a>