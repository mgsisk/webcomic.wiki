The <a href="//codex.wordpress.org/Plugin_API" target="_blank">WordPress Plugin API</a> is built around a vast array of **action and filter hooks** that allow plugin authors the flexibility to modify how WordPres works without having to hack it apart. They're very powerful, and Webcomic provides nearly 80 of it's own action and filter hooks that can be used to modify various aspects of the plugin. This page describes the various actions and filters Webcomic provides; for information on actually hooking into an action or filter, please <a href="//codex.wordpress.org/Writing_a_Plugin" target="_blank">see the WordPress Codex</a>.

## Actions

Action hooks execute code at specific points during execution, or when specific events occur.

### [webcomic_transcript_form_before](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered before webcomic transcript form output begins.

### [webcomic_transcript_form_must_log_in_after](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered if users must be registered and logged in to transcribe and the current user is not logged in.

### [webcomic_transcript_form_top](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered just after the opening `<form>` tag.

### [webcomic_transcript_form_logged_in_after](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered if the current user is registered and logged in.

### [webcomic_transcript_form_before_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered just before form field output begins.

### [webcomic_transcript_form_after_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered just after form field output ends.

### [webcomic_transcript_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered just before the closing `<form>` tag.

### [webcomic_transcript_form_after](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered after webcomic transcript form output has ended.

### [webcomic_transcript_form_closed](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Triggered if transcription is closed.

### [webcomic_loop_end](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L857)

Triggered during integration just before Webcomic content is appended to the end of a WordPress loop.

### [webcomic_loop_start](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L880)

Triggered during integration just before Webcomic content is prepended to the start of a WordPress loop.

### [webcomic_ipn](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L993)

Triggered prior to processing a Paypal IPN request.

### [webcomic_transcript_submit](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L1172)

Triggered prior to processing a user-submitted transcript.

### [webcomic_transcript_submitted](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L1172)

Triggered after processing a user-submitted transcript.

## Filters

Filter hooks modify text and other values Webcomic uses, such as [[template tag|Template Tags and Shortcodes]] output. Some filters appear multiple times because they are used in multiple locations. Filters should *always* return a value of the type specified in the following descriptions.

### `integer` [webcomic_upload_size_limit](https://github.com/mgsisk/webcomic/blob/master/-/php/config.php#L408)

Filters the maximum allowed upload size for poster uploads. Defaults to the value returned by `wp_max_upload_size`.

### `string` [webcomic_tweet](https://github.com/mgsisk/webcomic/blob/master/-/php/posts.php#L242)

Filters the tweet text pushed to Twitter whenever a webcomic is published. Defaults to the collection-specific tweet format.

### `string` [webcomic_verify_age_inline](https://github.com/mgsisk/webcomic/blob/master/-/php/shortcodes.php#L113)

Filters the output of the `verify_webcomic_age` shortcode. Defaults to a generic age verification message.

### `string` [webcomic_verify_role_inline](https://github.com/mgsisk/webcomic/blob/master/-/php/shortcodes.php#L137)

Filters the output of the `verify_webcomic_role` shortcode. Defaults to a generic role verification message.

### `string` [the_webcomic](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L437)

Filters the output of `the_webcomic`.

### `array` [get_related_webcomics](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L465)

Filters the webcomics returned by `get_related_webcomics` and used by `the_related_webcomics`.

### `string` [get_{$relative}_webcomic_join](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L547)

Filters the JOIN portion of the MySQL query used to retrieve relative webcomics, one of `next`, `previous`, `first`, `last`, or `random`.

### `string` [get_{$relative}_webcomic_where](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L547)

Filters the WHERE portion of the MySQL query used to retrieve relative webcomics, one of `next`, `previous`, `first`, `last`, or `random`.

### `string` [get_{$relative}_webcomic_sort](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L547)

Filters the SORT portion of the MySQL query used to retrieve relative webcomics, one of `next`, `previous`, `first`, `last`, or `random`.

### `string` [get_{$relative}_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L636)

Filters the relative webcomic URL returned by `get_relative_webcomic_link` and used by `previous_webcomic_link`, `next_webcomic_link`, `first_webcomic_link`, `last_webcomic_link`, and `random_webcomic_link`.

### `string` [get_random-nocache_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L652)

Filters the cache proof URL returned by `get_random_webcomic_link` and used by `relative_webcomic_link`.

### `string` [{$relative}_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L671)

Filters the output of the relative webcomic link template tags: `previous_webcomic_link`, `next_webcomic_link`, `first_webcomic_link`, `last_webcomic_link`, and `random_webcomic_link`.

### `string` [get_purchase_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L751)

Filters the URL returned by `get_purchase_webcomic_link` and used by `purchase_webcomic_link`.

### `string` [purchase_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L771)

Filters the output of `purchase_webcomic_link`.

### `string` [webcomic_collection_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L821)

Filters the output of `the_webcomic_collection`.

### `string` [webcomic_term_links-webcomic\d+_{$taxonomy}](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L870)

Filters the array of term links generated by `get_the_webcomic_term_list` and used by `the_webcomic_storylines` and `the_webcomic_characters`.

### `string` [the_webcomic_term_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L870)

Filters the output of `get_the_webcomic_term_list` used by `the_webcomic_storylines` and `the_webcomic_characters`.

### `string` [get_{$relative}_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L985)

Filters the URL returned by `get_relative_webcomic_term_link` and used by the

### `string` [get_random-nocache_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1016)

Filters the cache-proof URL returned by `get_random_webcomic_term_link` and used by `random_webcomic_link`.

### `string` [{$relative}_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1034)

Filters the output of the relative webcomic term link template tags: `previous_webcomic_storyline_link`, `next_webcomic_storyline_link`, `first_webcomic_storyline_link`, `last_webcomic_storyline_link`, `random_webcomic_storyline_link`, `previous_webcomic_character_link`, `next_webcomic_character_link`, `first_webcomic_character_link`, `last_webcomic_character_link`, `random_webcomic_character_link`.

### `string` [webcomic_term_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1099)

Filters the term title returned by `webcomic_term_title` and used by `webcomic_storyline_title` and `webcomic_character_title`.

### `string` [webcomic_term_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1116)

Filters the term description returned by `webcomic_term_description` and used by `webcomic_storyline_description` and `webcomic_character_description`.

### `string` [webcomic_term_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1132)

Filters the term image returned by `webcomic_term_image` and used by `webcomic_storyline_cover` and `webcomic_character_avatar`.

### `string` [webcomic_collection_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1171)

Filters the output of `webcomic_collection_description`.

### `string` [webcomic_collection_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1188)

Filters the the image returned by `webcomic_collection_image` and used by `webcomic_collection_poster`.

### `string` [webcomic_collection_print_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1205)

Filters the output of `webcomic_collection_print_amount`.

### `string` [webcomic_donation_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1237)

Filters the output of `webcomic_donation_amount`.

### `string` [webcomic_donation_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1259)

Filters the output of `webcomic_donation_fields`.

### `string` [webcomic_donation_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1300)

Filters the output of `webcomic_donation_form`.

### `string` [webcomic_print_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1330)

Filters the output of `webcomic_print_amount`.

### `string` [webcomic_print_adjustment](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1355)

Filters the output of `webcomic_print_adjustment`.

### `string` [webcomic_print_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1376)

Filters the output of `webcomic_print_fields`.

### `string` [webcomic_print_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1429)

Filters the output of `webcomic_print_form`.

### `string` [get_webcomic_transcripts_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1503)

Filters the URL returned by `get_webcomic_transcripts_link` and used by `webcomic_transcripts_link`.

### `string` [webcomic_transcripts_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1526)

Filters the output of `webcomic_transcripts_link`.

### `array` [get_webcomic_transcripts](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1579)

Filters the array of transcripts returned by `get_webcomic_transcripts`.

### `string` [the_webcomic_transcript_authors](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1604)

Filters the author list returned by `get_webcomic_transcript_authors` and used by `the_webcomic_transcript_authors`.

### `string` [the_webcomic_transcript_term_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1634)

Filters the output of `get_the_webcomic_transcript_term_list` used by `the_webcomic_transcript_languages`.

### `string` [webcomic_transcript_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1658)

Filters the output of `webcomic_transcript_fields`.

### `array` [webcomic_transcript_form_defaults](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Filters the array of default arguments used by `webcomic_transcript_form`.

### `array` [webcomic_transcript_form_default_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Filters the array of default fields used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_logged_in](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Filters the message displayed by `webcomic_transcript_form` for logged in users.

### `string` [webcomic_transcript_form_field_{$field}](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Filters the individual fields from the `$fields` argument used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_field_language](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Filters the webcomic transcript language field used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_field_transcript](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Filters the non-wysiwyg `<textarea>` field used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_field_submit](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1716)

Filters the submit button used by `webcomic_transcript_form`.

### `string` [webcomic_dropdown_transcript_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1881)

Filters the HTML returned by `webcomic_dropdown_transcript_terms` and used by `webcomic_dropdown_transcript_languages`.

### `string` [webcomic_list_transcript_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1961)

Filters the HTML returned by `webcomic_list_transcript_terms` and used by `webcomic_list_transcript_languages`.

### `string` [webcomic_dropdown_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2046)

Filters the HTML returned by `webcomic_list_transcript_terms` and used by `webcomic_dropdown_storylines` and `webcomic_dropdown_characters`.

### `string` [webcomic_collection_dropdown_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2129)

Filters the collection titles used by `webcomic_dropdown_collections`.

### `string` [webcomic_dropdown_collections](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2129)

Filters the output of `webcomic_dropdown_collections`.

### `string` [webcomic_list_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2268)

Filters the HTML returned by `webcomic_list_terms` and used by `webcomic_list_storylines` and `webcomic_list_characters`.

### `string` [webcomic_collection_list_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2354)

Filters the collection titles used by `webcomic_list_collections`.

### `string` [webcomic_list_collections](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2354)

Filters the output of `webcomic_list_collections`.

### `string` [webcomic_term_cloud](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2503)

Filters the HTML returned by `webcomic_term_cloud` and used by `webcomic_storyline_cloud` and `webcomic_character_cloud`.

### `string` [webcomic_collection_cloud](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2607)

Filters the output of `webcomic_collection_cloud`.

### `string` [webcomic_term_dropdown_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L5794)

Filters the term titles used by `webcomic_dropdown_storylines` and `webcomic_dropdown_characters`.

### `string` [webcomic_term_list_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L5909)

Filters the term titles used by `webcomic_list_storylines` and `webcomic_list_characters`.

### `string` [webcomic_term_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L5909)

Filters the term images used by `webcomic_list_storylines` and `webcomic_list_characters`.

### `string` [webcomic_term_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L5909)

Filters the term titles used by `webcomic_dropdown_transcript_languages`.

### `string` [webcomic_transcript_term_dropdown_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6023)

Filters the term titles used by `webcomic_dropdown_transcript_languages`.

### `string` [webcomic_transcript_term_list_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6096)

Filters the term titles used by `webcomic_list_transcript_languages`.

### `integer` [webcomic_upload_size_limit](https://github.com/mgsisk/webcomic/blob/master/-/php/taxonomy.php#L281)

Filters the maximum allowed upload size for cover and avatar uploads. Defaults to the value returned by `wp_max_upload_size`.

### `integer` [webcomic_upload_size_limit](https://github.com/mgsisk/webcomic/blob/master/-/php/taxonomy.php#L322)

Filters the maximum allowed upload size for cover and avatar uploads. Defaults to the value returned by `wp_max_upload_size`.

### `array` [webcomic_opengraph](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L316)

Filters the Open Graph data Webcomic adds to all Webcomic-related pages.