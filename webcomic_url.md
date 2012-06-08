Retrieves the URL to the chronologically-first, previous, next, or last webcomic post, or a randomly-selected webcomic post in the current collection.

## Usage

```php
<?php
first_webcomic_url( [ string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false ] );
previous_webcomic_url( [ string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false ] );
next_webcomic_url( [ string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false ] );
last_webcomic_url( [ string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false ] );
random_webcomic_url( [ string $taxonomy = '', mixed $terms = 0, integer $id = 0, boolean $global = false ] );
```

## Parameters

### taxonomy

The kind of term to limit the webcomic URL to. If provided, must be one of `webcomic_collection`, `webcomic_storyline`, or `webcomic_character`.

### terms

A term ID or array of term ID's the webcomic must belong to. Required if a `$taxonomy` is specified.

### id

The webcomic post ID that the webcomic URL will be relative to.

### global

See below.

## Return

The chronologically-first, previous, next, or last webcomic URL, or a randomly-chosen webcomic URL. If `$global` is specified, a parameterized URL will be used, like: `http://mydomain.com?relative_webcomic=next/webcomic_character/2,3,5/0`