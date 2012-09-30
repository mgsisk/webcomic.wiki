Render a purchase webcomic link.

```php
<?php purchase_webcomic_link( $format = '%link',  $link = '&curren;',  $the_post = false )
```

## Examples

```php
<?php
// render a link to purchase the current webcomic
purchase_webcomic_link();

// render a link to a random webcomic with a small preview
purchase_webcomic_link( '%link', '%thumbnail' );

// render a link to purchase the webcomic with an ID of 42
purchase_webcomic_link( '%link', 'Purchase prints of %title', 42 );
```

### Shortcode

```bbcode
// render a link to purchase the current webcomic
[purchase_webcomic_link]

// render a link to a random webcomic with a small preview
[purchase_webcomic_link link="%thumbnail"]

// render a link to purchase the webcomic with an ID of 42
[purchase_webcomic_link the_post="42"]Purchase prints of %title[/purchase_webcomic_link]
```

## Parameters

- `string` **$format** - Format string for the link. Should include the %link token, which will be replaced by the actual link.
- `string` **$link** - Format string for the link text. Accepts %title, %date, and image size tokens.
- `mixed` **$the_post** - The post object or ID to retrive the purchase link for.

## Uses

- [WebcomicTag::purchase_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L771)

### Filters

- [[purchase_webcomic_link|Actions and Filters#string-purchase_webcomic_link]]