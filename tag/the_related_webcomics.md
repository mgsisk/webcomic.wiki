Render a formatted list of related webcomics.

```php
<?php the_related_webcomics( $before = '',  $sep = ', ',  $after = '',  $image = '',  $limit = 5,  $storylines = true,  $characters = true,  $the_post = false )
```

## Examples

```php
<?php
// render a comma-separated list of up to five related webcomics
the_related_webcomics();

// render an ordered list of up to to ten webcomics related by characters using small images
the_related_webcomics( '<ol class="related-webcomics"><li>', '</li><li>', '</li></ol>', 'thumbnail', 10, false, true );

// render a comma-separated list of all webcomics related by storyline (excluding crossovers) to the post with an ID of 42
the_related_webcomics( '<h2>Related Webcomics</h2><p>', ', ', '</p>', '', 0, true, false, false, 42 );
```

### Shortcode

```bbcode
// render a comma-separated list of up to five related webcomics
[the_related_webcomics]

// render an ordered list of up to to ten webcomics related by characters using small images
[the_related_webcomics before="<ol class='related-webcomics'><li>" sep="</li><li>" after="</li></ol>" image="thumbnail" limit="10" storylines="false"]

// render a comma-separated list of all webcomics related by storyline (excluding crossovers) to the post with an ID of 42
[the_related_webcomics before="<h2>Related Webcomics</h2><p>" sep=", " after="</p>" limit="0" characters="false" crossovers="false" the_post="42"]
```

## Parameters

- `string` **$before** - Before list.
- `string` **$sep** - Separate items using this.
- `string` **$after** - After list.
- `string` **$image** - Image size to use when displaying webcomic images for links.
- `integer` **$limit** - The number of related webcomics to display.
- `boolean` **$storylines** - Match based on storylines.
- `boolean` **$characters** - Match based on characters.
- `mixed` **$the_post** - The post object or ID to match.

## Uses

- [WebcomicTag::the_related_webcomics](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L606)