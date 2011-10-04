Displays a properly formatted link to a randomly selected webcomic post.

## Usage

```php
<?php
random_webcomic_link( [ string $format = '%link', string $link = '%label', string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false ] );
```

## Parameters

### format

The format of the returned link. Should contain the `%link` token, which will be replace with the actual anchor tag.

### link

What to display for the link text. May contain the `%label` (default), `%title`, `%date`, `%thumb-small-#`, `%thumb-medium-#`, `%thumb-large-#`, and `%thumb-full-#` tokens.

### taxonomy
The kind of term to limit the randomly selected comic to. If provided, must be one of `webcomic_collection`, `webcomic_storyline`, or `webcomic_character`.

### terms
A term ID or array of term ID's the randomly selected comic must belong to. Required if a `$taxonomy` is specified.

### id
The webcomic post ID that the link will be related to.

### global
Uses a URL parameter instead of a standard URL for the displayed link.

## Return

A randomly selected webcomic post link, like <a href="#">Random Webcomic</a>