Verify a users age against collection age limit.

```php
<?php verify_webcomic_age( $collection = '',  $user = false,  $age = -1 )
```

## Examples

```php
<?php
if ( is_null( verify_webcomic_age() ) ) {
	// the current user's age has not be checked
} else if ( verify_webcomic_age() ) {
	// the current user is old enough to view content in the current collection
} else {
	// the current user is not old enough to view content in the current collection
}

if ( verify_webcomic_age( 'webcomic42' ) ) {
	// the current user is old enough to view content in webcomic collection 42
}

if ( verify_webcomic_age( 'webcomic42', 2 ) ) {
	// the user with an ID of 2 is old enough to view content in webcomic collection 42
}
```

### Shortcode

```bbcode
[verify_webcomic_age]
// the current user is old enough to view content in the current collection
[/verify_webcomic_age]

[verify_webcomic_age collection="webcomic42"]
// the current user is old enough to view content in webcomic collection 42
[/verify_webcomic_age]

[verify_webcomic_age collection="webcomic42" user="2"]
// the user with an ID of 2 is old enough to view content in webcomic collection 42
[/verify_webcomic_age]
```

## Parameters

- `string` **$collection** - The collection to verify against.
- `object` **$user** - The user to verify with (defaults to the current user).
- `integer` **$age** - Age (in years) to verify against. Overrides the collection age setting, or forces use of the collection age if -1.

## Uses

- [WebcomicTag::verify_webcomic_age](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L335)