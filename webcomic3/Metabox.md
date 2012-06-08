The Webcomic Metabox is displayed on the Add New Webcomic and Edit Webcomic pages. It provides a number of features directly related to webcomic posts, including setting a webcomic's collection, storylines, and characters, uploading webcomic files, managing transcripts, and adjusting print options.

## Collection, Storylines, and Characters

The first options in the metabox allow you to adjust the collection, storylines, and characters that relate to the webcomic post. Changing the collection will also change the available storylines and characters. It will *also* change where Webcomic looks for webcomic files related to the post, so if you're editing an existing Webcomic post and change it's collection any files bound to the post will be unbound when you save the change. Webcomic posts can only belong to one collection at a time, but you can assign multiple storylines and characters by holding `CTRL` or `CMD`.

## Files

Just below the collection, storyline, and character options is the file area. Here, Webcomic has a simple upload field that allows you to upload files directly to a webcomic post either individually or en-masse using a zipped archive (if your host supports it). Note that if you upload one or more files to a webcomic post that already has files matched with or bound to it the newly uploaded files will replace the previous files and the previous file will become orphaned.

Checking Overwrite will cause Webcomic to upload files even if another file already exists with the same name, overwriting it. Overwriting is only available to WordPress Editors and Administrators and can be useful, but care should be taken when using it as overwriting existing files may result in double binding if an overwritten file was already bound to another post.

If there are any orphaned files for the currently selected collection they will be displayed just above the file list. Selecting one or more orphans and saving your changes will bind them to the current post. If you're editing an existing webcomic post that already has one or more files bound to it the selected orphans will be added to the files already bound to the webcomic post. When multiple files are bound to a webcomic post they are ordered by filename, so you can change the order files are displayed in by renaming them.

Once a file has been matched with or bound to the webcomic post it will be listed with additional options to rename, regenerate thumbnails, bind or unbind, and delete it. Webcomic will also report which alternate sizes are available (large, medium, or small) and allow you to edit these by clicking the Edit link just after this info. You can also edit a files alternate and descriptive text. Alternate text is displayed if the file cannot be loaded for whatever reason, while descriptive text is usually displayed when a user hovers their mous cursor over the image.

## Transcripts

After the file list is the transcript area. Here, Webcomic provides a basic textarea with two dropdowns at the top. The left dropdown has the list of available transcribing languages; selecting a language will change the transcript displayed in the textarea. On the right are publishing controls for the currently selected transcript. By default these are Publish, Request Improvement, or Save as Draft. If a user has submitted a transcript for the selected language additional options to Restore Previous (if you were requesting improvement of a transcript) or Delete the transcript will also be available.

If you have WordPress' visual editor enabled you can use WordPress' own WYSIWYG editor to create and edit your transcripts. Just below the textarea is a checkbox labeled Allow Transcribing. This will default to the transcribing option you've specified on the [[settings]] page, but you can override that for a specific webcomic post by enabling or disabling transcribing here.

## Prints

At the bottom of the metabox are print options. Here, Webcomic allows you to enable or disable print sales for the current webcomic post and specify discounts or premiums on the cost and shipping for domestic, international, and original print sales that apply only to the current webcomic post. An additional checkbox indicates wether an original print has been sold; Webcomic will attempt to check this box whenever an original print is sold, but if it can't for whatever reason you can check it yourself here and save the changes to indicate that the original print for the current webcomic has been sold.