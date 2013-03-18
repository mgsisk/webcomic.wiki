The <a href="//codex.wordpress.org/Plugin_API" target="_blank">WordPress Plugin API</a> is built around a vast array of **action and filter hooks** that allow plugin authors the flexibility to modify how WordPres works without having to hack it apart. They're very powerful, and Webcomic provides a plethora of action and filter hooks that can be used to modify various aspects of the plugin. This page describes the various actions and filters Webcomic provides; for information on actually hooking into an action or filter, please <a href="//codex.wordpress.org/Writing_a_Plugin" target="_blank">see the WordPress Codex</a>.

## Actions

Action hooks execute code at specific points during execution, or when specific events occur.

### [webcomic_transcript_form_before](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered before webcomic transcript form output begins.

### [webcomic_transcript_form_must_log_in_after](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered if users must be registered and logged in to transcribe and the current user is not logged in.

### [webcomic_transcript_form_top](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered just after the opening `<form>` tag.

### [webcomic_transcript_form_logged_in_after](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered if the current user is registered and logged in.

### [webcomic_transcript_form_before_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered just before form field output begins.

### [webcomic_transcript_form_after_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered just after form field output ends.

### [webcomic_transcript_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered just before the closing `<form>` tag.

### [webcomic_transcript_form_after](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered after webcomic transcript form output has ended.

### [webcomic_transcript_form_closed](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Triggered if transcription is closed.

### [webcomic_ipn](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L331)

Triggered prior to processing a Paypal IPN request.

### [webcomic_transcript_submit](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L643)

Triggered prior to processing a user-submitted transcript.

### [webcomic_transcript_submitted](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L643)

Triggered after processing a user-submitted transcript.

### [webcomic_loop_end](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L1522)

Triggered during integration just before Webcomic content is appended to the end of a WordPress loop.

### [webcomic_loop_start](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L1546)

Triggered during integration just before Webcomic content is prepended to the start of a WordPress loop.

## Filters

Filter hooks modify text and other values Webcomic uses, such as [[template tag|Template Tags and Shortcodes]] output. Some filters appear multiple times because they are used in multiple locations. Filters should *always* return a value of the type specified in the following descriptions.

### `string` [webcomic_verify_age_inline](https://github.com/mgsisk/webcomic/blob/master/-/php/shortcodes.php#L128)

Filters the output of the `verify_webcomic_age` shortcode. Defaults to a generic age verification message.

### `string` [webcomic_verify_role_inline](https://github.com/mgsisk/webcomic/blob/master/-/php/shortcodes.php#L152)

Filters the output of the `verify_webcomic_role` shortcode. Defaults to a generic role verification message.

### `string` [the_webcomic](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L496)

Filters the output of `the_webcomic`.

### `integer` [webcomic_count](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L522)

Filters the webcomic-recognized attachment count returned by `webcomic_count`.

### `array` [get_related_webcomics](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L536)

Filters the webcomics returned by `get_related_webcomics` and used by `the_related_webcomics`.

### `string` [get_{$relative}_webcomic_join](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L649)

Filters the JOIN portion of the MySQL query used to retrieve relative webcomics, one of `next`, `previous`, `first`, `last`, or `random`.

### `string` [get_{$relative}_webcomic_where](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L649)

Filters the WHERE portion of the MySQL query used to retrieve relative webcomics, one of `next`, `previous`, `first`, `last`, or `random`.

### `string` [get_{$relative}_webcomic_sort](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L649)

Filters the SORT portion of the MySQL query used to retrieve relative webcomics, one of `next`, `previous`, `first`, `last`, or `random`.

### `string` [get_{$relative}_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L763)

Filters the relative webcomic URL returned by `get_relative_webcomic_link` and used by `previous_webcomic_link`, `next_webcomic_link`, `first_webcomic_link`, `last_webcomic_link`, and `random_webcomic_link`.

### `string` [{$relative}_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L785)

Filters the output of the relative webcomic link template tags: `previous_webcomic_link`, `next_webcomic_link`, `first_webcomic_link`, `last_webcomic_link`, and `random_webcomic_link`.

### `string` [get_purchase_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L859)

Filters the URL returned by `get_purchase_webcomic_link` and used by `purchase_webcomic_link`.

### `string` [purchase_webcomic_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L879)

Filters the output of `purchase_webcomic_link`.

### `string` [webcomic_collection_links](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L972)

Filters the array of collection links generated by `get_the_webcomic_collection_list` and used by `the_webcomic_collections`.

### `string` [the_webcomic_collection_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L972)

Filters the output of `get_the_webcomic_collection_list` used by `the_webcomic_collections`.

### `string` [webcomic_term_links-webcomic\d+_{$taxonomy}](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1032)

Deprecated (will be removed in Webcomic 4.1). Use the more generic `webcomic_term_links` filter.

### `string` [webcomic_term_links](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1032)

Filters the array of term links generated by `get_the_webcomic_term_list` and used by `the_webcomic_storylines` and `the_webcomic_characters`.

### `string` [the_webcomic_term_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1032)

Filters the output of `get_the_webcomic_term_list` used by `the_webcomic_storylines` and `the_webcomic_characters`.

### `string` [get_{$relative}_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1177)

Filters the URL returned by `get_relative_webcomic_term_link` and used by `previous_webcomic_storyline_link`, `next_webcomic_storyline_link`, `first_webcomic_storyline_link`, `last_webcomic_storyline_link`, `random_webcomic_storyline_link`, `previous_webcomic_character_link`, `next_webcomic_character_link`, `first_webcomic_character_link`, `last_webcomic_character_link`, `random_webcomic_character_link`.

### `string` [{$relative}_webcomic_term_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1216)

Filters the output of the relative webcomic term link template tags: `previous_webcomic_storyline_link`, `next_webcomic_storyline_link`, `first_webcomic_storyline_link`, `last_webcomic_storyline_link`, `random_webcomic_storyline_link`, `previous_webcomic_character_link`, `next_webcomic_character_link`, `first_webcomic_character_link`, `last_webcomic_character_link`, `random_webcomic_character_link`.

### `string` [webcomic_term_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1275)

Filters the term title returned by `webcomic_term_title` and used by `webcomic_storyline_title` and `webcomic_character_title`.

### `string` [webcomic_term_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1292)

Filters the term description returned by `webcomic_term_description` and used by `webcomic_storyline_description` and `webcomic_character_description`.

### `string` [webcomic_term_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1308)

Filters the term image returned by `webcomic_term_image` and used by `webcomic_storyline_cover` and `webcomic_character_avatar`.

### `get_webcomic_term_crossover_link` [Filters](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1326)

the URL returned by get_webcomic_term_crossover_link.

### `string` [webcomic_term_crossover_links](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1353)

Filters the array of collection links generated by `webcomic_term_crossovers` and used by `webcomic_storyline_crossovers` and `webcomic_character_crossovers`.

### `string` [webcomic_term_crossovers](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1353)

Filters the output of `webcomic_term_crossovers` used by `webcomic_storyline_crossovers` and `webcomic_character_crossovers`.

### `string` [webcomic_crossover_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1393)

Filters the output of `webcomic_crossover_title`.

### `string` [webcomic_crossover_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1413)

Filters the output of `webcomic_crossover_description`.

### `string` [webcomic_crossover_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1434)

Filters the the image returned by `webcomic_crossover_image` and used by `webcomic_crossover_poster`.

### `string` [webcomic_collection_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1458)

Filters the output of `webcomic_collection_title`.

### `string` [webcomic_collection_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1476)

Filters the output of `webcomic_collection_description`.

### `string` [webcomic_collection_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1491)

Filters the the image returned by `webcomic_collection_image` and used by `webcomic_collection_poster`.

### `string` [webcomic_collection_print_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1508)

Filters the output of `webcomic_collection_print_amount`.

### `string` [webcomic_collection_crossover_links](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1535)

Filters the array of collection links generated by `webcomic_collection_crossovers`.

### `string` [webcomic_collection_crossovers](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1535)

Filters the output of `webcomic_collection_crossovers`.

### `string` [webcomic_donation_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1588)

Filters the output of `webcomic_donation_amount`.

### `string` [webcomic_donation_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1607)

Filters the output of `webcomic_donation_fields`.

### `string` [webcomic_donation_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1640)

Filters the output of `webcomic_donation_form`.

### `string` [webcomic_print_amount](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1666)

Filters the output of `webcomic_print_amount`.

### `string` [webcomic_print_adjustment](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1688)

Filters the output of `webcomic_print_adjustment`.

### `string` [webcomic_print_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1709)

Filters the output of `webcomic_print_fields`.

### `string` [webcomic_print_form](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1748)

Filters the output of `webcomic_print_form`.

### `string` [get_webcomic_transcripts_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1815)

Filters the URL returned by `get_webcomic_transcripts_link` and used by `webcomic_transcripts_link`.

### `string` [webcomic_transcripts_link](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1838)

Filters the output of `webcomic_transcripts_link`.

### `array` [get_webcomic_transcripts](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1891)

Filters the array of transcripts returned by `get_webcomic_transcripts`.

### `string` [the_webcomic_transcript_authors](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1916)

Filters the author list returned by `get_webcomic_transcript_authors` and used by `the_webcomic_transcript_authors`.

### `string` [the_webcomic_transcript_term_list](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1946)

Filters the output of `get_the_webcomic_transcript_term_list` used by `the_webcomic_transcript_languages`.

### `string` [webcomic_transcript_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1970)

Filters the output of `webcomic_transcript_fields`.

### `array` [webcomic_transcript_form_defaults](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Filters the array of default arguments used by `webcomic_transcript_form`.

### `array` [webcomic_transcript_form_default_fields](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Filters the array of default fields used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_logged_in](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Filters the message displayed by `webcomic_transcript_form` for logged in users.

### `string` [webcomic_transcript_form_field_{$field}](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Filters the individual fields from the `$fields` argument used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_field_language](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Filters the webcomic transcript language field used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_field_transcript](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Filters the non-wysiwyg `<textarea>` field used by `webcomic_transcript_form`.

### `string` [webcomic_transcript_form_field_submit](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2024)

Filters the submit button used by `webcomic_transcript_form`.

### `string` [webcomic_dropdown_transcript_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2163)

Filters the HTML returned by `webcomic_dropdown_transcript_terms` and used by `webcomic_dropdown_transcript_languages`.

### `string` [webcomic_list_transcript_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2234)

Filters the HTML returned by `webcomic_list_transcript_terms` and used by `webcomic_list_transcript_languages`.

### `string` [webcomic_dropdown_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2311)

Filters the HTML returned by `webcomic_list_transcript_terms` and used by `webcomic_dropdown_storylines` and `webcomic_dropdown_characters`.

### `string` [webcomic_collection_dropdown_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2386)

Filters the collection titles used by `webcomic_dropdown_collections`.

### `string` [webcomic_dropdown_collections](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2386)

Filters the output of `webcomic_dropdown_collections`.

### `string` [collection_dropdown_webcomic_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2386)

Filters the webcomic titles used by `webcomic_dropdown_collections`.

### `string` [webcomic_list_terms](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2507)

Filters the HTML returned by `webcomic_list_terms` and used by `webcomic_list_storylines` and `webcomic_list_characters`.

### `string` [webcomic_collection_list_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2586)

Filters the collection titles used by `webcomic_list_collections`.

### `string` [webcomic_list_collections](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2586)

Filters the output of `webcomic_list_collections`.

### `string` [collection_list_webcomic_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2586)

Filters the webcomic titles used by `webcomic_list_collections`.

### `string` [webcomic_term_cloud](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2710)

Filters the HTML returned by `webcomic_term_cloud` and used by `webcomic_storyline_cloud` and `webcomic_character_cloud`.

### `string` [webcomic_collection_cloud](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L2806)

Filters the output of `webcomic_collection_cloud`.

### `string` [webcomic_term_dropdown_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6337)

Filters the term titles used by `webcomic_dropdown_storylines` and `webcomic_dropdown_characters`.

### `string` [term_dropdown_webcomic_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6337)

Fitlers the webcomic titles used by `webcomic_dropdown_storylines` and `webcomic_dropdown_characters`.

### `string` [webcomic_term_list_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6444)

Filters the term titles used by `webcomic_list_storylines` and `webcomic_list_characters`.

### `string` [webcomic_term_image](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6444)

Filters the term images used by `webcomic_list_storylines` and `webcomic_list_characters`.

### `string` [webcomic_term_description](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6444)

Filters the term titles used by `webcomic_dropdown_transcript_languages`.

### `string` [term_list_webcomic_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6444)

Fitlers the webcomic titles used by `webcomic_list_storylines` and `webcomic_list_characters`.

### `string` [webcomic_transcript_term_dropdown_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6540)

Filters the term titles used by `webcomic_dropdown_transcript_languages`.

### `string` [webcomic_transcript_term_list_title](https://github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L6607)

Filters the term titles used by `webcomic_list_transcript_languages`.

### `integer` [webcomic_upload_size_limit](https://github.com/mgsisk/webcomic/blob/master/-/php/taxonomy.php#L285)

Filters the maximum allowed upload size for cover and avatar uploads. Defaults to the value returned by `wp_max_upload_size`.

### `integer` [webcomic_upload_size_limit](https://github.com/mgsisk/webcomic/blob/master/-/php/taxonomy.php#L309)

Filters the maximum allowed upload size for cover and avatar uploads. Defaults to the value returned by `wp_max_upload_size`.

### `array` [webcomic_opengraph](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L482)

Filters the Open Graph data Webcomic adds to all Webcomic-related pages.

### `string` [webcomic_tweet](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L1016)

Filters the tweet text pushed to Twitter whenever a webcomic is published. Defaults to the collection-specific tweet format.

### `string` [webcomic_integrate_sort](https://github.com/mgsisk/webcomic/blob/master/webcomic.php#L1628)

Filters the sort order of webcomics on post type and taxonomy archive pages.