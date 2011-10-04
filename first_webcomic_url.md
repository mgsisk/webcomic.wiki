Retrieves the URL to the chronologically-first webcomic post.

## Usage

```php
<?php
first_webcomic_url( [string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false] )
```

## Parameters

### taxonomy

The kind of term to limit the first comic to. If provided, must be one of `webcomic_collection`, `webcomic_storyline`, or `webcomic_character`.

### terms

A term ID or array of term ID's the first comic must belong to. Required if a `$taxonomy` is specified.

### id

The webcomic post ID that the first comic URL will be relative to.

### global

See below.

## Return

The chronologically-first webcomic post URL, like: `http://mydomain.com/archive/chronologically-first-webcomic`. If `$global` is specified, a parameterized URL will be used, like: `http://mydomain.com?relative_webcomic=first/webcomic_character/2,3,5/0`