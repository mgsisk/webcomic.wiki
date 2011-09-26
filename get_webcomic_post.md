Shortcut function for retrieving a single webcomic.

Since WordPress [doesn't have a get_post filter](http://core.trac.wordpress.org/ticket/12955) that can be used to automatically add webcomic metadata to the post object we use get_posts with suppress_filters disabled and *any* for post_status as a work around.

## Usage
```php
<?php
	function get_webcomic_post( $id int );
```