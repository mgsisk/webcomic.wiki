Render the webcomic poster on a collection archive page.

```php
<?php webcomic_character_avatar( $size = 'full',  $character = 0,  $collection = '' )
```

## Examples

```php
<?php
// render the full size collection image
webcomic_character_avatar();

// assign the medium size character avatar for for the character with an ID of 42 in collection 42 to a variable for later use
$poster = WebcomicTag::webcomic_term_image( 'medium', 42, 'webcomic42' );
```

### Shortcode

```bbcode
// render the full size character avatar
[webcomic_character_avatar]

// render the medium size character avatar for for the character with an ID of 1 in collection 42
[webcomic_character_avatar size="medium" term="1" collection="webcomic42"]
```

## Parameters

- `string` **$size** - The size of the image to render.
- `integer` **$character** - Character ID to render the avatar for. Will use global term ID by default.
- `string` **$collection** - The collection the character belongs to.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_term_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1132)

### Filters

- [[webcomic_term_image|Actions and Filters#string-webcomic_term_image]]