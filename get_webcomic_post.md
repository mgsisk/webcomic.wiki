Shortcut function for retrieving a single webcomic.

Since WordPress [doesn't have a get_post filter](http://core.trac.wordpress.org/ticket/12955) that can be used to automatically add webcomic metadata to the post object we use get_posts with suppress_filters disabled and *any* for post_status as a work around.

## Usage
```php
<?php
	get_webcomic_post( integer $id );
```

## Parameters

### id

The post ID to retrieve information for.

## Return

A [post object](http://codex.wordpress.org/Function_Reference/get_post#Return) that includes the following additional properties:

### webcomic_files

An array of file information.

### webcomic_alternate

An array of alternate-text information.

### webcomic_description

An array of "description" (title text) information.

### webcomic_transcribe_toggle

True if transcribing is allowed for the specified webcomic post, false otherwise.

### webcomic_transcripts

An array of transcript information.

### webcomic_paypal

An array of PayPal information.