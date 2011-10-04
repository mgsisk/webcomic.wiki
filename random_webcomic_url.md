Retrieves a randomly-selected webcomic URL.

## Usage

```php
<?php
random_webcomic_url( [string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false] )
```

## Parameters

### taxonomy

The kind of term to limit the randomly-chosen comic to. If provided, must be one of `webcomic_collection`, `webcomic_storyline`, or `webcomic_character`.

### terms

A term ID or array of term ID's the randomly-chosen comic must belong to. Required if a `$taxonomy` is specified.

### id

The webcomic post ID that the URL will be related to.

### global

See below.

## Return

A randomly selected webcomic post URL, like: `http://mydomain.com/archive/randomly-selected-webcomic-post`. If `$global` is specified, a parameterized URL will be used, like: `http://mydomain.com?relative_webcomic=random/webcomic_character/2,3,5/0`