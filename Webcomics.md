Because managing your webcomics is so similar to managing any other post in WordPress we'll focus on the unique features related specifically to webcomic posts. Please <a href="//codex.wordpress.org/Administration_Panels#Posts_-_Make_some_content" target="_blank">see the WordPress Codex</a> for general information on using WordPress to create and manage posts.

## All Webcomics

Clicking on a collection link in the administrative sidebar will take you to the **All Webcomics** administrative page. This administrative page is almost exactly the same as <a href="//codex.wordpress.org/Posts_Screen" target="_blank">WordPress' own All Posts administrative page</a>, listing all of the webcomics for the current collection based on your <a href="//codex.wordpress.org/Posts_Screen#Screen_Options" target="_blank">Screen Options</a> and what [[post features|Post Settings]] you have enabled. The only unique column here is the untitled column just after the checkbox column which displays small previews of any image attached to a webcomic. Clicking one of these previews will take you to the <a href="//codex.wordpress.org/Media_Add_New_Screen#Edit_Media" target="_blank">Edit Media</a> administrative page for that image.

### Filtering Options

In addition to the <a href="//codex.wordpress.org/Posts_Screen#Filtering_Options" target="_blank">typical WordPress filters</a> found at the top of the webcomics table Webcomic provides an **Orphaned** filter. Orphaned webcomics have no attached imagery, and clicking the Orphaned filter will show only those webcomics without imagery.

### Actions

Just like normal posts, you have the ability to <a href="//codex.wordpress.org/Posts_Screen#Using_Selection.2C_Actions.2C_and_Apply" target="_blank">quickly edit single or multiple webcomics</a> from the All Webcomics page. A handful of additional options are available when both Quick Editing or Bulk Editing webcomics:

- **Allow Transcribing** - Enables or disables user transcription for the webcomic.
- **Sell Prints** - Enables or disables print sales for the webcomic.
- **Original Print Available** - Whether or not an original, traditional-media print is available for the webcomic.

### Special Note: Screen Options

The All Webcomics administrative page includes a number of <a href="//codex.wordpress.org/Posts_Screen#Screen_Options" target="_blank">screen options</a> that let you customize both the visible columns and number of webcomics per page (just like WordPress' own All Posts administrative page). Due to <a href="//core.trac.wordpress.org/ticket/18323" target="_blank">a bug in WordPress</a>, however, it is not possible to change the number of webcomics displayed per page.

## Adding and Editing Webcomics

You can add a new webcomic to a collection by clicking the **Add New** link on the All Webcomics page or in the administrative sidebar. To edit an existing webcomic, just click it's title or the **Edit** link that pops up when you hover over it in the webcomics table on the All Webcomics page. Like the All Webcomics page, the **Add New Webcomic** and **Edit Webcomic** pages are <a href="//codex.wordpress.org/Writing_Posts" target="_blank">suspiciously similar to WordPress' own add/edit post pages</a>, with a few Webcomic-specific additions.

### Webcomic Media

[[-/img/media-field.png|align=right|float]]

In the right sidebar should be the **Webcomic Media** post field, which displays any imagery attached to the webcomic. Webcomic uses WordPress' own media features for image management, and will automatically recognize any images attached to a webcomic post and display small previews of them in the Webcomic Media post field. Clicking any of these will take you to the **Gallery** tab of <a href="//codex.wordpress.org/Inserting_Images_into_Posts_and_Pages" target="_blank">WordPress' media uploader</a>. If the webcomic has no attached media an **Add Attachments** link will appear which displays the media uploader when clicked, allowing you to upload new images for the webcomic. The Webcomic Media post field preview will update once you've dismissed the upload popup.

Webcomic will treat any images attached to a webcomic post as part of the webcomic image, displaying them one after the other on your site. You can change the order Webcomic will display multiple images in from the Gallery tab. Just drag the images into the order you'd like and click **Save all changes**.

### Special Note: Attaching vs Inserting

Note that you don't have to *insert* images into a webcomic post; Webcomic automatically recognizes images attached to a post and has [[dedicated template tags and shortcodes|Template Tags and Shortcodes]] for displaying these images. Inserting your images directly into the post is not necessary and may cause images to display more than once.

### Webcomic Commerce

<center>[[-/img/commerce-field.png]]</center>

Just below the main post editor you'll see the **Webcomic Commerce** <a href="//codex.wordpress.org/Writing_Posts#Descriptions_of_Post_Fields" target="_blank">post field</a>. From here you can change wether prints should be sold for the webcomic, adjust the domestic, international, and original print prices and shipping costs for the webcomic, and change the original, traditional-media print availability for the webcomic. Price and shipping adjustments are made as a percentage of the [[base collection price|Commerce Settings]]. To reduce the cost, just enter a negative value (like -50). The **Totals** will automatically update to show how the change would affect the final price of the webcomic print, but nothing will be saved until you save the webcomic.

### Webcomic Transcripts

<center>[[-/img/transcripts-field.png]]</center>

Below the Webcomic Commerce post field should be the **Webcomic Transcripts** post field. From here you can enable or disable user transcription for the webcomic, as well as see any transcripts that have been submitted for the webcomic. Clicking a transcript title will take you to the [[edit transcript page|Transcripts]].