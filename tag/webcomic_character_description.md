Render the description for a webcomic character.

```php
<?php webcomic_character_description( $character = 0,  $collection = '' )
```

## Examples

```php
<?php
// render the description of a webcomic character on the character archive page
webcomic_character_description();

// assign the description of the webcomic character with an ID of 1 from collection 42 to a variable for later use
$description = WebcomicTag::webcomic_term_description( 1, 'webcomic42_character' );
```

### Shortcode

```bbcode
// render the description of a webcomic character on the character archive page
[webcomic_character_description]

// render the description of the webcomic character with an ID of 1 from collection 42
[webcomic_character_description term="1" collection="webcomic42"]
```

## Parameters

- `integer` **$character** - Character ID to render a description for. Will use global term ID by default.
- `string` **$collection** - The collection the character belongs to.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_term_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1116)

### Filters

- [[webcomic_term_description|Actions and Filters#string-webcomic_term_description]]