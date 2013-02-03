Webcomic's **Touch Gestures** feature allows readers to browse through your webcomic using the following swipe gestures:

- ← (1 finger) Previous Webcomic
- →  (1 finger) Next Webcomic
- ← (2 fingers) First Webcomic
- → (2 fingers) Last Webcomic
- ↓ (2 fingers) Random Webcomic
- ↑  (2 fingers) Purchase Webcomic

Both [[the Integrate option|Configuring]] and [[Webcomic-ready themes|Themes]] have built-in support for touch gestures, but if you're customizing an existing theme or building your own you'll need to do a tiny bit of setup to get touch gesures working.

## How Touch Gestures Work

Webcomic handles the technical bits related to touch gestures, but it requires a small amount of setup to get going. We don't want to completely break the normal touch gesture functionality of whatever device a reader is using, so we need to tell Webcomic where it should check for gestures. This is done with a **webcomic gestures container**:

```html
<div data-webcomic-gestures>
<!-- Webcomic will take over when readers perform certain gestures in this section of the page -->
</div>
```

That's it! Webcomic will recognize when readers perform the above gestures inside of the marked `<div>` and act accordingly. This is [[almost exactly like using a keyboard shortcut|Keyboard Shortcuts]], so Webcomic needs some functional navigation links inside of the gesture container:

```php
<div data-webcomic-gestures>
	<?php the_webcomic(); ?>
	<nav><?php previous_webcomic_link(); ?> | <?php next_webcomic_link(); ?></nav>
</div>
```

Unlike keyboard shortcuts, you can have any number of gesture containers on a page:

```php
<div data-webcomic-gestures>
	<?php the_webcomic(); ?>
	<nav><?php previous_webcomic_link(); ?> | <?php next_webcomic_link(); ?></nav>
</div>

<?php /* Somewhere else on the page, in a different loop... */ ?>

<div data-webcomic-gestures>
	<?php the_webcomic(); ?>
	<nav><?php previous_webcomic_link(); ?> | <?php next_webcomic_link(); ?></nav>
</div>
```

Webcomic will recognize gestures in each of these containers separately and act accordingly.