Webcomic organizes continuities (webcomics, storylines, and characters) into *collections* which can be created, managed, and deleted from the Collections page. The Collections page is similar to other WordPress taxonomy management pages, with an Add New Collection form on the left and a listing of all your existing collections on the right.

## Creating a Collection

To create a new collection just fill out the form on the left (only a name is required) and click Create Collection. During creation Webcomic will attempt to create a collection directory named after the collection slug that will be used to store all of the files (webcomic images, storyline and collection covers, and character avatars) uploaded to the collection.

For example, if you create a new collection titled My Awesome Comic, the slug will be my-awesome-comic (if you didn't provide a different one). In a normal installation, webcomic will attempt to create a `/wp-content/webcomic/my-awesome-comic` directory, and a `/thumbs` directory inside of it for storing small, medium, and large-size thumbnails. If there are any issues, Webcomic will alert you and ask that you create the directories manually before using the new collection.

## Managing Existing Collections

Existing collections are displayed on the right and can be edited, set as default, or deleted from here. Deleting a collection will also delete any storylines and characters associated with it (along with their associated covers and avatars) and convert any webcomic posts in the collection to regular WordPress posts. Any webcomic files uploaded to the collection will not be deleted.

Setting the default collection controls which set of webcomics, storylines, and characters are displayed by default on the Webcomics, Storylines, and Characters administrative pages, as well as which collection is selected by default on the Add New Webcomic page. The default collection cannot be deleted, as Webcomic requires at least one collection to assign webcomic posts to.

Clicking the name of a collection or the Edit link just below it's name will take you to the Edit Collection page. From here, you can modify the various attributes of your collection:

- **Cover:** Each collection can have a unique cover image associated with it ot display on your site. If you've already uploaded a cover image you'll also have options to edit thumbnail sizes, regenerate thumbnails, or delete the cover image form here.
- **Name:** The name is used to identify the collection throughout your site.
- **Slug:** The slug is the URL-friendly version of the name. The webcomic files for a collection are stored in a directory named after the collection slug, so if your collection has a slug of "my-awesome-comic", the files for that collection will be stored in `/wp-content/webcomic/my-awesom-comic`. Changing the slug will rename this directory.
- **Age:** The minimum recommended age for the collection. If age verification is enabled and the collection age is equal to or greater than the minimum verification age users will be required to verify their age before viewing pages related to the collection.
- **Bookends:** Bookends are WordPress Pages users will be directed to if they are viewing the first or last webcomic in the collection and click first/previous or next/last, respectively. They can provide a "coming soon" page or brief introductory for users to be directed to when they reach the beginning or end of a collection.
- **Prints:** These settings allow you to enable or disable print sales for any new webcomics in the selected collection, as well as set discounts or premiums for domestic, international, and original prints that will apply to all webcomics in the collection.
- **Description:** The description is useful for providing an explanation of the collection. If you haven't disabled visual editing you can edit the description using WordPress' own WYSIWYG editor.
- **Restrict:** Restricts access of webcomics and pages related to the collection to registered, logged in users only.
- **Theme:** Allows you to specify an alternative theme to use for pages related to the selected collection.

When you've finished editing your collection click Update Collection to save your changes, or Cancel to return to the Collections page without saving.