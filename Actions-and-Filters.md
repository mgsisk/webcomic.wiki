Webcomic, like WordPress itself, includes a number of action and filter hooks you can use to customize the way Webcomic works. See the [WordPress Codex page on the Plugin API](http://codex.wordpress.org/Plugin_API) for more information about using action and filter hooks.

## Actions

### webcomic_verify_age

Runs before Webcomic processes information submitted by an age verification form.

### webcomic_submit_transcript

Runs before Webcomic process information submitted by a transcribe form.

### webcomic_transcribe_form_closed

Runs if transcribing is closed for the current webcomic post (instead of displaying the transcribe form).

### webcomic_transcribe_form_must_log_in_after

Runs after the "you must login" message is displayed if users must be registered and logged-in to transcribe.

### webcomic_transcribe_form_before

Runs before the default transcribing form is displayed.

### webcomic_transcribe_form_top

Runs just after the opening `<form>` tag is output, before any other form fields have been displayed.

### webcomic_transcribe_form_logged_in_as_after

Runs after the "you're transcribing as" message is displayed if users are logged in.

### webcomic_transcribe_form_fields_before

Runs before the default set of transcribe form fields are displayed.

### webcomic_transcribe_form_after

Runs after the default set of transcribe form fields are displayed.

### webcomic_transcribe_form

Runs after the transcribe form has been generated, but before the closing `</form>` tag has been displayed.

### webcomic_transcribe_form_after

Runs after the transcribe form has been displayed.

## Filters

### webcomic_initialize_class

Applied to the name of the class used to initialize webcomic ("webcomic" by default).

### webcomic_post_slug

Applied to the slug prefix used in URL's to individual webcomic's (defaults to "archive").

### webcomic_collection_slug

Applied to the slug prefix used in URL's to collection archive pages (defaults to "collection").

### webcomic_storyline_slug

Applied to the slug prefix used in URL's to storyline archive pages (defaults to "storyline").

### webcomic_character_slug

Applied to the slug prefix used in URL's to character archive pages (defaults to "character").

### webcomic_get_object

Applied to the output of get_webcomic_object.

### webcomic_get_the_object

Applied to the output of get_the_webcomic_object.

### webcomic_get_embed

Applied to the output of get_webcomic_embed.

### webcomic_get_the_embed

Applied to the output of get_the_webcomic_embed.

### webcomic_get_relative

Applied to the output of get_relative_webcomics.

### webcomic_get_relative_url

Applied to the output of get_relative_webcomic_url.

### webcomic_get_relative_link

Applied to the output of get_relative_wecomic_link.

### webcomic_get_purchase_url

Applied to the output of get_purchase_webcomic_url.

### webcomic_get_purchase_link

Applied to the output of get_purchase_webcomic_link.

### webcomic_get_bookmark_url

Applied to the output of get_bookmark_webcomic_url.

### webcomic_get_bookmark_link

Applied to the output of get_bookmark_webcomic_link.

### webcomic_get_related

Applied to the output of get_related_webcomics.

### webcomic_get_the_related

Applied to the output of get_the_related_webcomics.

### webcomic_get_buffer

Applied to the output of get_buffer_webcomics.

### webcomic_get_the_buffer

Applied to the output of get_the_buffer_webcomics.

### webcomic_get_verify_form

Applied to the output of get_webcomic_verify_form.

### webcomic_get_verify_age

Applied to the output of get_webcomic_verify_age.

### webcomic_get_the_donation_ammount

Applied to the output of get_the_webcomic_donation_amount.

### webcomic_get_donation_fields

Applied to the output of get_webcomic_donation_fields.

### webcomic_get_donation_form

Applied to the output of get_webcomic_donation_form.

### webcomic_get_purchase_cost

Applied to the output of get_webcomic_purchase_cost.

### webcomic_get_the_purchase_cost

Applied to the output of get_the_webcomic_purchase_cost.

### webcomic_get_purchase_adjustment

Applied to the output of get_webcomic_purchase_adjustment.

### webcomic_get_the_purchase_adjustement

Applied to the output of get_the_webcomic_purchase_adjustement.

### webcomic_get_purchase_fields

Applied to the output of get_purchase_webcomic_fields.

### webcomic_get_purchase_form

Applied to the output of get_purchase_webcomic_form.

### webcomic_transcribe_default_fields

Applied to the default fields used to build the transcribe form in get_webcomic_transcribe_form.

### webcomic_transcribe_defaults

Applied to the default arguments used in get_webcomic_transcribe_form.

### webcomic_transcribe_form_must_log_in

Applied to the "you must login to transcribe" message displayed by get_webcomic_transcribe_form.

### webcomic_transcribe_form_title

Applied to the title displayed at the top of the transcribe form displayed by get_webcomic_transcribe_form.

### webcomic_transcribe_form_submitted

Applied to the "your transcript has been submitted" message displayed by get_webcomic_transcribe_form.

### webcomic_transcribe_form_logged_in_as

Applied to the "you are transcribing as" message displayed by get_webcomic_transcribe_form.

### webcomic_transcribe_form_notes_before

Applied to the message displayed before the transcribe form by get_webcomic_transcribe_form.

### webcomic_transcribe_form_field_{name}

Applied to each form field specified in the "fields" argument of get_webcomic_transcribe_form.

### webcomic_transcribe_form_field_language

Applied to the language field displayed by get_webcomic_transcribe_form.

### webcomic_transcribe_form_field_transcript

Applied to the transcript field displayed by get_webcomic_transcribe_form.

### webcomic_transcribe_form_notes_after

Applied to the message displayed after the transcribe form by get_webcomic_transcribe_form.

### webcomic_transcribe_form_field_submit

Applied to the submit field displayed by get_webcomic_transcribe_form.

### webcomic_get_transcribe_form_fields

Applied to the output of get_webcomic_transcribe_form_fields.

### webcomic_get_transcribe_form_languages

Applied to the output of get_webcomic_transcribe_form_languages.

### webcomic_get_transcript_info

Applied to the output of get_webcomic_transcript_info.

### webcomic_get_transcript_class

Applied to the output of get_webcomic_transcript_class.

### webcomic_get_term_info

Applied to the output of get_webcomic_term_info.

### webcomic_get_post_terms

Applied to the output of get_webcomic_post_terms.

### webcomic_get_the_post_terms

Applied to the output of get_the_webcomic_post_terms.

### webcomic_get_relative_terms

Applied to the output of get_relative_webcomic_terms.

### webcomic_get_relative_term_url

Applied to the output of get_relative_webcomic_term_url.

### webcomic_get_relative_term_link

Applied to the output of get_relative_webcomic_term_link.

### webcomic_get_the_terms

Applied to the output of get_the_webcomic_terms.

### webcomic_get_the_archive

Applied to the output of get_the_webcomic_archive.

### webcomic_archive_year

Applied to the default year format ysed by get_webcomic_archive (YYYY by default).

### webcomic_archive_month

Applied to the default month format used by get_webcomic_archive (Month YYYY by default).

### webcomic_archive_day

Applied to the default date format used by get_webcomic_archive (the WordPress date format by default).

### webcomic_verify_lifetime

Applied to the length of time the age verification cookie is saved (30000000 by default).

### webcomic_verify_age_template

Applied to the name of the template file Webcomic looks for when loading the age verification template (webcomic_verifyage.php by default).

### webcomic_verify_fail_template

Applied to the name of the template file Webcomic looks for when loading the age verification failed template (webcomic_verifyfail.php by default).

### webcomic_purchase_print_template

Applied to the name of the template file Webcomic looks for when loading the purchase print template (webcomic_purchaseprint.php by default).

### webcomic_bookmark_lifetime

Applied to the length of time the bookmark cookie is saved (30000000 by default).

### webcomic_content_restrict

Applied to the string displayed in place of content for login-restricted webcomic posts.

### webcomic_content_verify

Applied to the string displayed in place of content for age-restricted webcomic posts.

### webcomic_content_verify_fail

Applied to the string displayed in place of content for age-restricted webcomic posts if the user is too young to view the content.

### webcomic_retrieve_image

Applied to the string used for generating HTML output of a Webcomic image. When using this filter, the string should contain the following tokens (which Webocmic will replace with appropriate information): %size, %url, %heightwidth, %alt, and %des.

### webcomic_retrieve_flash

Applied to the string used for generating HTML output of a Webcomic flash file. When using this filter, the string should contain the following tokens (which Webocmic will replace with appropriate information): %size, %uid, %url, %width, %height, %alt, and %des.

### webcomic_flash_version

Applied to the Flash version number passed to swfObject when displaying flash files (defaults to 9).

### webcomic_retrieve_files

Applied to the arrray of file information returned by Webcomic's `retrieve` method.

### webcomic_match_key

Applied to the post information used for matching (the post date in YYYY-MM-DD format by default). This filter allows you to change the matching criteria Webcomic uses when attempting to match orphaned files with orphaned posts.