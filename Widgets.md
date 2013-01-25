Widgets are a useful WordPress feature that lets you add bits of functionality to *widgetized* areas of your site without having to know anything about [[template tags or shortcodes|Template Tags and Shortcodes]]. If your active theme has any widgetized areas you can add widgets to them from the **Appearance > Widgets** administrative page. We'll go over the widgets Webcomic adds here; for more general information on working with widgets please <a href="//codex.wordpress.org/WordPress_Widgets" target="_blank">see the WordPress codex page on widgets</a>.

## Dynamic Webcomic

Displays a [[dynamically navigable webcomic|Dynamic Navigation]]. Using this widget requires that [[dynamic navigation|Configuring]] be enabled.

<center>[[-/img/widget-dynamic-webcomic1.png]]<br>[[-/img/widget-dynamic-webcomic2.png]]</center>

- **Title** - A title to display with the widget.
- **Collection** - The collection to display webcomics from. Selecting *(current collection)* will use whatever collection Webcomic has determined the current page is related to. This may result in *no collection being specified* in ambiguous situations (like on the site homepage) in which case the widget will not appear.
- **Start with first webcomic** - Displays the first (chronologically) webcomic instead of the most recently published by default.

## Recent Webcomics

Displays a list of recently published webcomics from the selected collection. Checking **Show webcomic previews** will display small image previews of each webcomic in the list.

<center>[[-/img/widget-recent-webcomics.png]]</center>

- **Title** - A title to display with the widget.
- **Collection** - The collection to list webcomics from. Selecting *(current collection)* will use whatever collection Webcomic has determined the current page is related to. This may result in *no collection being specified* in ambiguous situations (like on the site homepage) in which case the widget will not appear.
- **Webcomics to show** - The maximum number of webcomics to display in the list.
- **Show webcomic previews** - Display small image previews instead of text links.

## Webcomic Link

Displays a link to the first, last, or a random webcomic in the selected collection.

<center>[[-/img/widget-webcomic-link.png]]</center>

- **Title** - A title to display with the widget.
- **Target** - What webcomic the link should point to in the collection, either *first* (chronologically), *last* (chronologically), or a *random* webcomic.
- **Collection** - The collection to link webcomics from. Selecting *(current collection)* will use whatever collection Webcomic has determined the current page is related to. This may result in *no collection being specified* in ambiguous situations (like on the site homepage) in which case the widget will not appear.
- **Link** - The link text to display. Also accepts a number of special tokens (displayed just below the input for reference).

## Webcomic Donation

Displays a [[donation form|webcomic_donation_form]] readers can use to donate money via Paypal. Using this widget requires that at least one of your collections have a valid [[business email|Commerce Settings]].

<center>[[-/img/widget-webcomic-donation1.png]]<br>[[-/img/widget-webcomic-donation2.png]]</center>

- **Title** - A title to display with the widget.
- **Label** - Text to display on the donation button.
- **Collection** - The collection the donation button is for. Only collections with a valid [[business email|Commerce Settings]] will be available.

## Webcomic Collections

Displays a [[list|webcomic_list_collections]], [[dropdown|webcomic_dropdown_storylines]], or [[cloud|webcomic_collection_cloud]] of Webcomic collections. This is useful if you'd like to display an archive of all the webcomics on your site.

<center>[[-/img/widget-webcomic-collections.png]]</center>

- **Title** - A title to display with the widget.
- **Format** - How to display the collections: as a list, dropdown, or cloud.
- **Show webcomics** - Show webcomics organized by collection instead of just collections.
- **Show collection posters** - Display small collection posters instead of text links (not applicable for the *dropdown* format).
- **Show webcomic counts** - Display the total webcomic count for each collection.
- **Show webcomic previews** - Display small image previews instead of text links for webcomics (only if *show webcomics* is selected; not applicable for the *dropdown* format).
- **Link to the beginning of collections** - Point collection links to the first webcomic in the collection instead of the collection archive page.

## Webcomic Storylines

Displays a [[list|webcomic_list_storylines]], [[dropdown|webcomic_dropdown_storylines]], or [[cloud|webcomic_storyline_cloud]] of Webcomic storylines from the selected collection. This is useful if you'd like to display an archive of webcomics organized by storylines.

<center>[[-/img/widget-webcomic-storylines.png]]</center>

- **Title** - A title to display with the widget.
- **Format** - How to display the storylines: as a list, dropdown, or cloud.
- **Collection** - The collection to list storylines from. Selecting *(current collection)* will use whatever collection Webcomic has determined the current page is related to. This may result in *no collection being specified* in ambiguous situations (like on the site homepage) in which case the widget will not appear.
- **Show webcomics** - Show webcomics organized by storyline instead of just storylines.
- **Show storyline covers** - Display small storyline covers instead of text links (not applicable for the *dropdown* format).
- **Show webcomic counts** - Display the total webcomic count for each storyline.
- **Show webcomic previews** - Display small image previews instead of text links for webcomics (only if *show webcomics* is selected; not applicable for the *dropdown* format).
- **Link to the beginning of storylines** - Point storyline links to the first webcomic in the storyline instead of the storyline archive page.

## Webcomic Characters

Displays a [[list|webcomic_list_characters]], [[dropdown|webcomic_dropdown_characters]], or [[cloud|webcomic_character_cloud]] of Webcomic characters from the selected collection. This is useful if you'd like to display an archive of webcomics organized by characters.

<center>[[-/img/widget-webcomic-characters.png]]</center>

- **Title** - A title to display with the widget.
- **Format** - How to display the storylines: as a list, dropdown, or cloud.
- **Collection** - The collection to list characters from. Selecting *(current collection)* will use whatever collection Webcomic has determined the current page is related to. This may result in *no collection being specified* in ambiguous situations (like on the site homepage) in which case the widget will not appear.
- **Show webcomics** - Show webcomics organized by character instead of just characters.
- **Show character avatars** - Display small character avatars instead of text links (not applicable for the *dropdown* format).
- **Show webcomic counts** - Display the total webcomic count for each character.
- **Show webcomic previews** - Display small image previews instead of text links for webcomics (only if *show webcomics* is selected; not applicable for the *dropdown* format).
- **Link to the first appearance of characters** - Point character links to the first webcomic the character appears in instead of the character archive page.