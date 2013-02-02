Return the number of Webcomic-recognized attachments.

```php
<?php webcomic_count( $the_post = false )
```

## Examples

```php
<?php
// display the number of Webcomic-recognized attachments found on the current post
echo webcomic_count();

if ( 1 < webcomic_count() ) {
	// the current post has more than one Webcomic-recognized attachment
}

if ( 3 === webcomic_count( 42 ) {
	// the post with an ID of 42 has exactly three Webcomic-recognized attachments.
}
```

## Parameters

- `mixed` **$the_post** - The

## Uses

- [WebcomicTag::webcomic_count](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L465)

### Filters

- [[webcomic_count|Actions and Filters#integer-webcomic_count]]