This section of the guide is a catch-all for various Webcomic features that don't really fit anywhere else.

## OpenGraph and Twitter Card Support

Webcomic includes <a href="//ogp.me" target="_blank">OpenGraph</a> and <a href="//dev.twitter.com/docs/cards" target="_blank">Twitter Card</a> support for all Webcomic-related pages. You don't have to do anything to enable this; Webcomic will automatically add appropriate OpenGraph `<meta>` tags to the `<head>` of any page it recognizes as being related to your webcomic. 

### Opting-in for Twitter Cards

Although Webcomic automatically generates the necessary `<meta>` tags for Twitter Cards they won't show up on Twitter unless you opt-in and Twitter approves the integration. This process only needs to be done once for your entire site. Visit <a href="//dev.twitter.com/docs/cards" target="_blank">Participate in Twitter Cards</a> to opt-in. You can find appropriate URL's to use for the **Example Summary Card URL** and **Example Photo Card URL** in the Twitter Settings section of the Help tab on any [[collection settings|Webcomic Collections]] administrative page.

## Internationalization

Webcomic fully supports <a href="//codex.wordpress.org/I18n_for_WordPress_Developers" target="_blank">WordPress' i18n functions</a> for translation. There aren't any translations available for Webcomic yet, but if you would like to translate Webcomic into your language (or already have) please [let the developer know](//github.com/mgsisk/webcomic/issues) so it can be listed here and included in official releases.

## Parameterized URL's

Webcomic supports a number of parameterized URL's for finding the first, last, or a random Webcomic in a particular (or randomly selected) collection. To get the last webcomic for a randomly selected collection, you can use:

```html
http://mydomain.com/?last_webcomic
```

To get the first webcomic in collection 42, you can use:

```html
http://mydomain.com/?first_webcomic=webcomic42
```

To get a random webcomic in collection 42 excluding webcomics from the storyline with an ID of 27, you can use:

```html
http://mydomain.com/?random_webcomic=webcomci42&excluded_terms=27&taxonomy=webcomic42_storyline
```

These URL's accept a number of parameters, and are also supported for storyline and character links. If you want to get really creative try using [WebcomicTag::get_relative_webcomic_link](//github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L763) and [WebcomicTag::get_relative_webcomic_term_link()](//github.com/mgsisk/webcomic/blob/master/-/php/tags.php#L1182) to generate parameterized URL's.