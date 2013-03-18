Render a complete transcription form for templates.

```php
<?php webcomic_transcript_form( $args = array(),  $transcript = false,  $the_post = false )
```

### Arguments

- `array` **$fields** - An array of fields for unregistered users to fill out. Each array element should have a descriptive key and the full HTML output for the value.
- `string` **$language_field** - HTML output for the transcript language field.
- `string` **$transcript_field** - HTML output for the transcript content field. Used when $wysiwyg_editor is `false`.
- `string` **$must_log_in** - Error text to display when users must be logged in to transcribe.
- `string` **$logged_in_as** - Text to display when a user is already logged in.
- `string` **$transcript_notes_before** - Transcription notes displayed to unregistered users before the `$fields` are output.
- `string` **$transcript_notes_after** - Transcription notes displayed at the bottom of the form before the submit button.
- `string` **$transcript_notes_success** - Text displayed after a transcript has been successfully submitted.
- `string` **$transcript_notes_failure** - Text displayed if an error occurs during transcript submission.
- `string` **$id_form** - ID to use for the `<form>` element.
- `string` **$title_submit** - Title text to display for the transcript submission form.
- `string` **$label_submit** - Text to display for the submit button.
- `mixed` **$wysiwyg_editor** - Whether to display a WYSIWYG transcript editor. May pass an array of arguments for `wp_editor()`.

## Examples

```php
<?php
// render the standard transcript form
webcomic_transcript_form();

// render a WYSIWYG transcript form
webcomic_transcript_form( array( 'wysiwyg_editor' => true ) );

// render a WYSIWYG transcript editor with a custom title to update the transcript with an ID of 42
webcomic_transcript_form( array( 'wysiwyg_editor' => true, 'title_submit' => 'Improve this Transcript' ), 42 );
```

## Parameters

- `array` **$args** - Options for strings, fields etc in the form.
- `mixed` **$transcript** - The transcript to update on submission.
- `mixed` **$the_post** - The post object or ID to generate the form for.

## Uses

- [WebcomicTag::webcomic_transcript_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

### Actions

- [[webcomic_transcript_form_before|Actions and Filters#webcomic_transcript_form_before]]
- [[webcomic_transcript_form_must_log_in_after|Actions and Filters#webcomic_transcript_form_must_log_in_after]]
- [[webcomic_transcript_form_top|Actions and Filters#webcomic_transcript_form_top]]
- [[webcomic_transcript_form_logged_in_after|Actions and Filters#webcomic_transcript_form_logged_in_after]]
- [[webcomic_transcript_form_before_fields|Actions and Filters#webcomic_transcript_form_before_fields]]
- [[webcomic_transcript_form_after_fields|Actions and Filters#webcomic_transcript_form_after_fields]]
- [[webcomic_transcript_form|Actions and Filters#webcomic_transcript_form]]
- [[webcomic_transcript_form_after|Actions and Filters#webcomic_transcript_form_after]]
- [[webcomic_transcript_form_closed|Actions and Filters#webcomic_transcript_form_closed]]

### Filters

- [[webcomic_transcript_form_defaults|Actions and Filters#array-webcomic_transcript_form_defaults]]
- [[webcomic_transcript_form_default_fields|Actions and Filters#array-webcomic_transcript_form_default_fields]]
- [[webcomic_transcript_form_logged_in|Actions and Filters#string-webcomic_transcript_form_logged_in]]
- [[webcomic_transcript_form_field_{$field}|Actions and Filters#string-webcomic_transcript_form_field_%7B%24field%7D]]
- [[webcomic_transcript_form_field_language|Actions and Filters#string-webcomic_transcript_form_field_language]]
- [[webcomic_transcript_form_field_transcript|Actions and Filters#string-webcomic_transcript_form_field_transcript]]
- [[webcomic_transcript_form_field_submit|Actions and Filters#string-webcomic_transcript_form_field_submit]]