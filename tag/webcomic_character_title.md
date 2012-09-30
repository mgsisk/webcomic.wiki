Render the webcomic character name on a character archive page.

```php
<?php webcomic_character_title( $prefix = '',  $character = 0,  $collection = '' )
```

## Examples

```php
<?php
// render the character name
webcomic_character_title();

// assign the title of the character with an id of 42 in the 'webcomic42' collection to a variable for later use
$character_title = WebcomicTag::webcomic_term_title( 'Character: ', 42, 'webcomic42' );
```

### Shortcode

```bbcode
// render the character title
[webcomic_character_title]

// render the title of the character with an id of 1 in the 'webcomic42' collection with a prefix
[webcomic_character_title term="1" collection="webcomic42"]Character: [/webcomic_character_title]
```

## Parameters

- `string` **$prefix** - Content to display before the title.
- `mixed` **$character** - Character object or ID to render the title for. Will use global term ID by default.
- `string` **$collection** - The collection the character belongs to.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_term_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1099)

### Filters

- [[webcomic_term_title|Actions and Filters#string-webcomic_term_title]]