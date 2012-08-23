Transcripts are a useful (but entirely optional) way to extend the accessibility of your webcomics. They can enhance <abbr title="Search Engine Optimization">SEO</abbr>, improve your own site search, and offer a relatively simple way to provide the text of your comic in multiple languages. Managing transcripts is [very similar to working with other posts in WordPress](//codex.wordpress.org/Administration_Panels#Posts_-_Make_some_content), so we'll focus on the unique differences related to Webcomic transcripts.

## Not Typical Posts

It's important to remember that transcripts are **supplemental** to [[webcomic posts|Webcomics]]. Transcripts aren't directly accessible from your site; there's no URL that will take you directly to a Webcomic transcript. They also don't support a number of typical post features, including discussions, featured images, excerpts, and custom fields. Transcripts also don't support titles; Webcomic will automatically title transcripts for you.

## All Transcripts

Clicking on **Webcomic Transcripts** in the administrative sidebar will take you to the **All Transcripts** page. This administrative page is almost exactly the same as [WordPress' own All Posts administrative page](//codex.wordpress.org/Posts_Screen), listing all of the Webcomic transcripts based on your [Screen Options](//codex.wordpress.org/Posts_Screen#Screen_Options).

### Filtering Options

In addition to the [typical WordPress filters](//codex.wordpress.org/Posts_Screen#Filtering_Options) found at the top of the webcomics table Webcomic provides an **Orphaned**. Orphaned transcripts are not attached to a parent [[webcomic post|Webcomics]], and clicking the Orphaned filter will show only those transcripts without a parent.

## Adding and Editing Transcripts

You can add a new webcomic to a collection by clicking the **Add New** link on the All Transcripts page or in the administrative sidebar. To edit an existing transcript, just click it's title or the **Edit** link that pops up when you hover over it in the webcomics table on the All Transcripts page. Like the All Transcripts page, the **Add New Transcript** and **Edit Transcript** pages are [suspiciously similar to WordPress' own add/edit post pages](//codex.wordpress.org/Writing_Posts), with a few Webcomic-specific additions and omissions.

### Parent Webcomic

<center>[[-/img/parent-webcomic-field.png]]</center>

Just below the main post editor you'll see the **Parent Webcomic** [post field](//codex.wordpress.org/Writing_Posts#Descriptions_of_Post_Fields). From here you can change what [[webcomic post|Webcomics]] the transcript is associated with, selecting the [[collection|Webcomic Collections]] and then the webcomic from their respective dropdown menus. If the selected webcomic has any attached imagery it will be displayed here as well so you can easily reference the comic while writing or editing a transcript. You can also toggle whether readers can transcribe the parent webcomic directly from here; just check or uncheck **Allow transcribing** and save the transcript to update the parent webcomic.

### Transcript Authors

<center>[[-/img/transcript-authors-field.png]]</center>

WordPress only supports one author per a post, but if you're [[allowing readers to submit transcripts|Transcript Settings]] you may end up with a transcript that has multiple authors. These authors will be recorded in the **Transcript Authors** post field, including the Name and Email address provided by the author, his or her personal URL, IP address, and the Date and time when the transcript was submitted. Additional authors can be added by clicking **Add Author** and filling in the author's information (only a Name is required). Existing authors can be deleted by checking the box next to the author and saving the transcript.

## User Transcription

The biggest difference between Webcomic transcripts and typical WordPress posts is that you [[may opt to allow readers to submit their own transcripts|Transcript Settings]]. Reader-submitted transcripts are never published directly to your site; they'll be saved as a draft, and you'll need to manually publish them before they appear on your site.

### Requesting Improvement

Instead of publishing a transcript you can ask readers to improve it by [setting it's status to **Pending Review**](//codex.wordpress.org/Writing_Posts#Descriptions_of_Post_Fields). Transcripts that are Pending Review will be displayed in the transcript editing form for your users, where they can edit the transcript and resubmit it. Transcripts use [WordPress' own post revision system](//codex.wordpress.org/Revision_Management) to ensure you never lose a decent transcript because of a malicious user.