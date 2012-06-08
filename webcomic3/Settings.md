Once you have Webcomic installed you'll probably want to adjust a few settings. The Settings page is only accessible to WordPress Administrators, and allows you to alter various aspects of how Webcomic works.

## Integration

When enabled, Webcomic will attempt to integrate webcomics into your currently active WordPress theme automatically, including displaying the most recent webcomic on the homepage and displaying webcomics on single webcomic pages. This option is provided as a convenient way for users with little or no experience with things like HTML, CSS, and PHP to use Webcomic with any WordPress theme. It is not intended to be used with any of the official Webcomic-ready themes, and more advanced users are encouraged to use Webcomic's template tags for greater customization and control.

## Shortcuts

When enabled, users will be able to browse your webcomic using the following keyboard shortcuts:

- Left Arrow: Previous Webcomic, Storyline, or Character
- Right Arrow: Next Webcomic, Storyline, or Character
- Shift + Left Arrow: First Webcomic, Storyline, or Character
- Shift + Right Arrow: Last Webcomic, Storyline, or Character
- Shift + Up Arrow: Purchase Webcomic
- Shift + Down Arrow: Random Webcomic, Storyline, or Character
- Ctrl/Cmd + Shift + Down: Bookmark Webcomic
- Ctrl/Cmd + Shift + Left: Return to Bookmarked Webcomic
- Ctrl/Cmd + Shift + Up: Remove Bookmarked Webcomic

## Security

When enabled, Webcomic will obscure filenames during upload by appending a short, randomized string to them, making it nearly impossible for users to guess what the next file in sequentially named webcomics would be. Webcomic will also create index files in each of your collection directories to ensure that users cannot see a list of comic files stored in them if they navigate to the directory via a URL.

## Verification

When enabled, users will be required to provide their birthday before viewing pages related to any collection rated at or above the verification age. For example, if the verification age is 18 and one of your collections is rated for users 21 or older, age verification is required for that collection. Users who haven't already entered their age will be redirected to the Age Verification form, and users that have filled out their age but are too young for the content will be blocked from viewing it. Registered users birthday's will be saved to their WordPress profile so they don't have to enter it every time they visit the site.

## Buffers

When enabled, Webcomic will periodically check to see if your buffer (webcomics scheduled to post sometime in the future) is going to expire in the number of days you specify. If it will, Webcomic will e-mail you reminders (once per day) that you need to start working on getting more webcomics scheduled before your buffer runs out. Buffer alert e-mails are sent to the e-mail specified in your WordPress settings.

## Feeds

When enabled, Webcomic will include webcomic files of the size you specify (full, large, medium, or small) in your site feeds so subscribed users can see your webcomic (or a smaller preview) without actually visiting your site.

## Transcripts

When enabled, users will be able to submit transcripts for your webcomics in the languages you select. You may specify wether anyone can transcribe or if users must provide a name and e-mail address or register and login before transcribing. User transcribing can be enabled or disabled per-webcomic.

Webcomic will e-mail you whenever a new transcript is submitted by a user, giving you the option to publish, request improvement of, or discard the transcript. If you request improvement of a transcript and a malicious user submits a bogus transcript you can restore the previously saved transcript from the Edit Webcomic page.

## Thumbnails

These settings determine the dimensions of the thumbnails Webcomic generates when uploading files. Thumbnails are only generated for jpg, gif, and png images, and may be edited individually after a file has been uploaded. If you would like to disable automatic thumbnail generation enter a width and height for each size that is larger than the dimensions of your actual webcomic files.

## Paypal

These settings provide a simple way of selling prints of your webcomics and accepting donations. Webcomic uses the information you provide to generate the necessary form fields that will enable print sales; it does not handle any of the transaction details. Paypal manages the transactions, and a Paypal account is required to use these features.

Your business should be the e-mail address associated with the Paypal account you plan to use for all transactions on your site, and you should select an appropriate currency for these transactions. If you suspect something may be wrong with your print selling options you can also enable instant payment notification (IPN) logging. When enabled, Webcomic will save all transaction details to a text file in the webcomic plugin directory.

When selling prints, you can select to sell them individually or using a Paypal shopping cart. Selling prints individually is faster, but using a shopping cart will make it easier for users to purchase multiple prints at a time. Due to their unique nature *original* prints are are always sold individually using the single item method.

You can also configure the price and shipping for domestic, international, and original prints independently. These prices can be further adjusted with premiums or discounts set for entire collections and on individual webcomics. When accepting donations, you can choose to specify a fixed donation amount or allow users to specify their own donation amount by leaving the amount at zero.