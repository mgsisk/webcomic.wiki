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