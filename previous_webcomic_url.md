Retrieves the URL to the chronologically-previous webcomic post.

## Usage

```php
<?php
previous_webcomic_url( [string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false] )
```

## Parameters

### taxonomy

The kind of term to limit the previous comic to. If provided, must be one of `webcomic_collection`, `webcomic_storyline`, or `webcomic_character`.

### terms

A term ID or array of term ID's the previous comic must belong to. Required if a `$taxonomy` is specified.

### id

The webcomic post ID that the previous comic URL will be relative to.

### global

See below.

## Return

The chronologically-previous webcomic post URL, like: `http://mydomain.com/archive/chronologically-previous-webcomic`. If `$global` is specified, a parameterized URL will be used, like: `http://mydomain.com?relative_webcomic=previous/webcomic_character/2,3,5/0`