Render the description for a webcomic storyline.

```php
<?php webcomic_storyline_description( $storyline,  $collection = '' )
```

## Examples

```php
<?php
// render the description of a webcomic storyline on the storyline archive page
webcomic_storyline_description();

// assign the description of the webcomic storyline with an ID of 1 from collection 42 to a variable for later use
$description = WebcomicTag::webcomic_term_description( 1, 'webcomic42_storyline' );
```

### Shortcode

```bbcode
// render the description of a webcomic storyline on the storyline archive page
[webcomic_storyline_description]

// render the description of the webcomic storyline with an ID of 1 from collection 42
[webcomic_storyline_description term="1" collection="webcomic42"]
## Examples

```php
<?php

## Parameters

- `integer` **$storyline** - Storyline ID to render a description for. Will use global term ID by default.
- `string` **$collection** - The collection the storyline belongs to.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_term_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1116)

### Filters

- [[webcomic_term_description|Actions and Filters#string-webcomic_term_description]]