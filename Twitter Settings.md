These settings allow you to connect a Twitter account with the [[collection|Webcomic Collections]] via a *Twitter Application*. Anytime a new webcomic is published in the collection a status update will be made to the account you authorize in the format you specify using your Twitter Application.

<center>[[-/img/twitter-settings1.png]]</center>

## Creating Your Twitter Application

Visit <a href="//dev.twitter.com/apps/new" target="_blank">Twitter Developers</a> to create a new Twitter Application. You'll need to sign in with a Twitter account (any will do; this does *not* have to be the account you plan on tweeting new webcomics to) and then fill in the required information. The optional *Callback URL* setting of your Twitter Application must be set to your site URL (you can find the correct URL in the **Help** tab on the collection settings administrative page).

Once created, go to the *Settings* tab for your Twitter Application and ensure that *Read and Write* is selected for *Application Type*. Then return to the **Details** tab and copy the **Consumer Key** and **Consumer Secret** values into their respective fields on the collection settings administrative page. If the keys are entered correctly a **Sign in with Twitter** option will appear in the **Authorized Account** area on the collection settings administrative page.

<center>[[-/img/twitter-settings2.png]]</center>

Clicking the **Sign in with Twitter** link will direct you to Twitter's site, where you'll need to authorize your Twitter Application to tweet to your Twitter account. Once authorized you can return to the collection settings administrative page. Webcomic will display the Twitter username that has been linked to the collection in the **Authorized Account** section. You can revoke this authorization at anytime from your Twitter settings, or simply remove the **Consumer Key** and **Consumer Secret** settings, which will prevent Webcomic from connecting to your Twitter Application.

## Tweet Format

Once you're all linked up you can customize the **Tweet Format** used when Webcomic posts to your Twitter account. The Tweet Format accepts a number of tags, but don't go crazy; remember the **140 character limit**:

- **%url** - A <a href="//codex.wordpress.org/Function_Reference/the_shortlink" target="_blank">shortlink</a> to the webcomic post, or the full permalink if no shortlink is available. The **%permalink** tag will always use the full permalink.
- **%date** - The publish date of the webcomic.
- **%time** - The publish time of the webcomic.
- **%title** - The title of the webcomic.
- **%author** - The display name used by the author that published the webcomic.
- **%site-url** - The URL to your website.
- **%site-name** - The name of your website.
- **%collections** - The names of all collections related to the webcomic (it's own and any crossovers) converted to <a href="//support.twitter.com/entries/49309-what-are-hashtags-symbols" target="_blank">hash tags</a>. Use **%collection** for just the webocmic's own collection or **%xcollections** for just the collections it crosses over with.
- **%collection-names** - The names of all collections related to the webcomic (it's own and any crossovers). Use **%collection-name** for just the webcomic's own collection or **%xcollection-names** for just the collections it crosses over with.
- **%storylines** - The names of all storylines the webcomic is a part of, converted to <a href="//support.twitter.com/entries/49309-what-are-hashtags-symbols" target="_blank">hash tags</a>. Use **%!storylines** to exclude crossovers or **%xstorylines** to only include crossovers.
- **%storyline-names** - The names of all storylines the webcomic is a part of. Use **%!storyline-names** to exclude crossovers or **%xstoryline-names** to only include crossovers.
- **%characters** - The names of all characters appearing in the webcomic, converted to <a href="//support.twitter.com/entries/49309-what-are-hashtags-symbols" target="_blank">hash tags</a>. Use **%!characters** to exclude crossovers or **%xcharacters** to only include crossovers.
- **%character-names** - The names of all characters appearing in the webcomic. Use **%!character-names** to exclude crossovers or **%xcharacter-names** to only include crossovers.
- **%taxonomy-names** - The names of any taxonomy terms associated with the webcomic. Use **%taxonomy** to rend the terms as <a href="//support.twitter.com/entries/49309-what-are-hashtags-symbols" target="_blank">hash tags</a>. The actual tokens available are based on the collections [[post taxonomy settings|Post Settings]]. For example, to display the tags associated with a webcomic the correct token would be **%post_tag-names**.
- **%field:{the-key}** - The value of a webcomic post custom field specified by the custom field key. The key must be wrapped in curly braces.

## Upload Media

When **Upload Media** is selected Webcomic will send the first full-size media attachment along with the tweet it publishes. The media attachment will be uploaded to pic.twitter.com and displayed with the tweet.