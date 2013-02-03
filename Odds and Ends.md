This section of the guide is a catch-all for various Webcomic features that don't really fit anywhere else. Some of these are more advanced than what we've discussed so far, but not quite advanced enough for the [[advanced topics]] section. Others are transparent features that Webcomic takes care of mostly automatically, but warrant special mention.

## OpenGraph and Twitter Card Support

Webcomic includes <a href="//ogp.me" target="_blank">OpenGraph</a> and <a href="//dev.twitter.com/docs/cards" target="_blank">Twitter Card</a> support for all Webcomic-related pages. You don't have to do anything to enable this; Webcomic will automatically add appropriate OpenGraph `<meta>` tags to the `<head>` of any page it recognizes as being related to your webcomic. 

### Opting-in for Twitter Cards

Although Webcomic automatically generates the necessary `<meta>` tags for Twitter Cards they won't show up on Twitter unless you opt-in and Twitter approves the integration. This process only needs to be done once for your entire site. Visit <a href="//dev.twitter.com/docs/cards" target="_blank">Participate in Twitter Cards</a> to opt-in. You can find appropriate URL's to use for the **Example Summary Card URL** and **Example Photo Card URL** in the Twitter Settings section of the Help tab on any [[collection settings|Webcomic Collections]] administrative page.

## Internationalization

Webcomic fully supports <a href="//codex.wordpress.org/I18n_for_WordPress_Developers" target="_blank">WordPress' i18n functions</a> for translation. There aren't any translations available for Webcomic yet, but if you would like to translate Webcomic into your language (or already have) please [let the developer know](//github.com/mgsisk/webcomic/issues) so it can be listed here and included in official releases.

## Global URLs

Universal URLs provide flexible but consistent links to various webcomics on your site. At there most basic these URLs can point to the first, last, or a random webcomic in a random-selected collection. If your site URL is **http://domain.com**, for example, universal URLs would look like:

- First Webcomic: http://domain.com?first_webcomic
- Last Webcomic: http://domain.com?last_webcomic
- Random Webcomic: http://domain.com?random_webcomic

We can get more specific by adding a collection, like:

- http://domain.com?first_webcomic=webcomic42
- http://domain.com?last_webcomic=webcomic42
- http://domain.com?random_webcomic=webcomic42

If that isn't enough we can get even more specific. Universal URLs support most of the arguments of [[first_webcomic_link]], [[last_webcomic_link]], and [[random_webcomic_link]]:

- http://domain.com?first_webcomic=webcomic42&excluded_terms=7
- http://domain.com?last_webcomic=webcomic42&in_same_term=12&taxonomy=storyline
- http://domain.com?last_webcomic=webcomic42&in_same_term=12&taxonomy=storyline&excluded_terms=7

There are also storyline and character versions of universal URLs:

- http://domain.com?first_webcomic_term
- http://domain.com?last_webcomic_term
- http://domain.com?random_webcomic_term

And–like the normal universal URLs–we can get very specific:

- http://domain.com?first_webcomic_term=webcomic42_storyline
- http://domain.com?last_webcomic_term=webcomic42_character&target=first
- http://domain.com?random_webcomic_term=webcomic42_character&target=last

See the arguments accepted by [[first_webcomic_character_link]] / [[first_webcomic_storyline_link]], [[last_webcomic_character_link]] / [[last_webcomic_storyline_link]], and [[random_webcomic_character_link]] / [[random_webcomic_storyline_link]] for more information.