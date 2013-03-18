Render a list of webcomic storylines.

```php
<?php webcomic_list_storylines( $args = array() )
```

### Arguments

- `string` **$id** - Value of the id attribute of the list element.
- `mixed` **$class** - String or array of additional classes for the list element.
- `string` **$before** - Content to display before the output.
- `string` **$after** - Content to display after the output.
- `boolean` **$ordered** - Use `<ol>` instead of `<ul>`.
- `boolean` **$hierarchical** - Whether to indent child terms.
- `boolean` **$collection** - The collection storylines must belong to.
- `string` **$orderby** - What field to sort terms by. Defaults to 'term_group'.
- `object` **$walker** - Custom walker object. Defaults Walker_WebcomicTerm_List.
- `string` **$feed** - Text or image URL to use for a term feed link.
- `string` **$feed_type** - The type of feed to link to.
- `integer` **$depth** - How deep the walker should run. Defaults to 0 (all levels). A -1 depth will result in flat output.
- `boolean` **$webcomics** - Whether to display a list of webcomic posts grouped by term. The 'hide_empty' argument is ignored when $webcomics is true.
- `string` **$webcomic_order** - How to order webcomics, one of 'ASC' or 'DESC'. Defaults to 'ASC'.
- `string` **$webcomic_orderby** - What field to order webcomics by. Defaults to 'date'. See WP_Query for details.
- `string` **$webcomic_image** - Size of the webcomic image to use for webcomic links.
- `boolean` **$show_count** - Whether to display the total number of webcomics in a term.
- `boolean` **$show_description** - Whether to display term descriptions.
- `boolean` **$show_image** - Size of the term image to use for term links.
- `string` **$target** - The target url for terms, one of 'archive', 'first', 'last', or 'random'. Defaults to 'archive'.
- `integer` **$selected** - The ID of the selected term or webcomic.

## Examples

```php
<?php
// render a list of storylines with at least one webcomic in the current collection
webcomic_list_storylines();

// render an ordered list of all storylines in collection 42 linked to the beginning of each storyline
webcomic_list_storylines( array( 'collection' => 'webcomic42', 'hide_empty' => false, 'target' => 'first', 'ordered' => true ) );

// render a list of published webcomic thumbnails grouped by storyline in collection 42 with storyline descriptions
webcomic_list_storylines( array( 'collection' => 'webcomic42', 'show_description' => true, 'webcomics' => true, 'webcomic_image' => 'thumbnail' ) );
```

### Shortcode

```bbcode
// render a list of storylines with at least one webcomic in the current collection
[webcomic_list_storylines]

// render an ordered list of all storylines in collection 42 linked to the beginning of each storyline
[webcomic_list_storylines collection="webcomic42" hide_empty="false" target="first" ordered="true"]

// render a list of published webcomic thumbnails grouped by storyline in collection 42 with storyline descriptions
[webcomic_list_storylines collection="webcomic42" show_description="true" webcomics="true" webcomic_image="thumbnail"]
```

## Parameters

- `array` **$args** - Array of arguments. See function description for detailed information.

## Uses

- [WebcomicTag::get_webcomic_collection](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L25)
- [WebcomicTag::webcomic_list_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2507)

### Filters

- [[webcomic_list_terms|Actions and Filters#string-webcomic_list_terms]]