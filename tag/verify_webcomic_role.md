Verify a users role against allowed collection roles.

```php
<?php verify_webcomic_role( $collection = '',  $user = false,  $roles = array() )
```

## Examples

```php
<?php
if ( is_null( verify_webcomic_role() ) ) {
	// the current user is not logged in
} else if ( verify_webcomic_role() ) {
	// the current user has permission to view content in the current collection
} else {
	// the current user does not have permission to view content in the current collection
}

if ( verify_webcomic_role( 'webcomic42' ) ) {
	// the current user has permission  to view content in webcomic collection 42
}

if ( verify_webcomic_role( 'webcomic42', 2 ) ) {
	// the user with an ID of 2 has permission to view content in webcomic collection 42
}
```

### Shortcode

```bbcode
[verify_webcomic_role]
// the current user has permission to view content in the current collection
[/verify_webcomic_role]

[verify_webcomic_role collection="webcomic42"]
// the current user has permission  to view content in webcomic collection 42
[/verify_webcomic_role]

[verify_webcomic_role collection="webcomic42" user="2"]
// the user with an ID of 2 has permission to view content in webcomic collection 42
[/verify_webcomic_role]
```

## Parameters

- `string` **$collection** - The collection to verify against.
- `object` **$user** - The user to verify with (defaults to the current user).
- `array` **$roles** - The role or roles users must belong to. Overrides the collection role setting, or forces use of the collection role setting if -1.

## Uses

- [WebcomicTag::verify_webcomic_role](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L374)