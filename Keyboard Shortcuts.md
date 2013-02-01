Webcomic's **Keyboard Shortcuts** feature allows readers to browse through your webcomic using the following keyboard shortcuts:

- ← Previous Webcomic
- → Next Webcomic
- Shift + ← First Webcomic
- Shift + → Last Webcomic
- Shift + ↓ Random Webcomic
- Shift + ↑ Purchase Webcomic

By default, Webcomic just grabs the first hyperlink on the page that matches the shortcut (technically speaking that's an `<a>` tag with an `href` attribute and an appropriate `class`, like `previous-webcomic-link`) and sends the user there. This works perfectly if you only have one webcomic (with navigation) on a page, but what if you have something like:

```php
<div id="sidebar-comic">
	<?php the_webcomic(); ?>
	<nav><?php previous_webcomic_link(); ?> | <?php next_webcomic_link(); ?></nav>
</div>

<?php /* Somewhere else on the page, in a different loop... */ ?>

<div>
	<?php the_webcomic(); ?>
	<nav><?php previous_webcomic_link(); ?> | <?php next_webcomic_link(); ?></nav>
</div>
```

As the `sidebar-comic` ID hints that first webcomic is probably unrelated to the *main* webcomic that appears later in the page. We probably want keyboard shortcuts to browse that main webcomic, not some unrelated sidebar comic. Here, though, if the reader presses ← Webcomic is going to grab the URL of the first webcomic's `previous-webcomic-link` and start navigating that.

To make sure Webcomic is always browsing the correct comic when using keyboard shortcuts we can tell it where to look using by using a **webcomic shortcuts container**:

```php
<div id="sidebar-comic">
	<?php the_webcomic(); ?>
	<nav><?php previous_webcomic_link(); ?> | <?php next_webcomic_link(); ?></nav>
</div>

<?php /* Somewhere else on the page, in a different loop... */ ?>

<div data-webcomic-shortcuts>
	<?php the_webcomic(); ?>
	<nav><?php previous_webcomic_link(); ?> | <?php next_webcomic_link(); ?></nav>
</div>
```

With the `data-webcomic-shortcuts` attribute in place Webcomic will **only** search for links to use for shortcuts inside of the marked container. This gives us a simple way of ensuring that keyboard shortcuts always navigating the webcomic we want them to. If multiple webcomic shortcut containers appear on the same page Webcomic will look for shortcut links in the first one it finds and ignore the others.