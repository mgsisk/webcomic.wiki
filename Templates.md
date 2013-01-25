Webcomic utilizes a number of unique <a href="//codex.wordpress.org/Templates" target="_blank">templates</a> for certain features, allowing you to customize the display of webcomic prints, restricted access messages, webcomic transcripts, and more. These custom templates must be named appropriately and placed in a `webcomic` directory inside of the current theme directory (either the active theme or the theme you've selected for a given collection). Note that the integrate templates aren't necessary for [[Webcomic-ready themes|Themes]], but are useful if you'd like to customize how Webcomic displays various features when using [[integrate|Configuring]] with non-Webcomic themes.

## Feeds

```
feed-{$collectionID}.php || feed.php
```

Handles the display of webcomic previews in site feeds when feed integration is enabled. Content must be assigned to the `$prepend` or `$append` variables to display additional content above or below the normal post content (direct output may cause errors). An `$attachments` array is available that contains Webcomic-recognized WordPress media objects, and a `$feed_size` variable is available that holds the selected feed preview size for the current collection.   

If no feed template can be found Webcomic will use the bundled template found at [`-/php/integrate/feed.php`](//github.com/mgsisk/webcomic/blob/master/-/php/integrate/feed.php).

### Example

```php
<?php
global $post;

$prepend = sprintf( '<p><a href="%s">', get_permalink( $post->ID ) );

foreach ( $attachments as $attachment ) {
	$prepend .= wp_get_attachment_image( $attachment->ID, $feed_size );
}

$prepend .= '</a></p>';
```

## Prints

```
prints-{$postID}.php || prints-{$postSlug}.php || prints-{$collectionID} || prints.php
```

Handles the display of webcomic print pages, accessed by using the [[purchase_webcomic_link]] template tag, by adding `/prints` to the end of webcomic post URL's (when pretty permalinks are enabled), or by adding a `prints` URL parameter to a webcomic post URL. This template is useful for presenting print purchasing options in a unique way.

If no prints template can be found the prints page will be identical to the single post page.

### Example

```php
<?php the_header(); ?>

<table>
	<tr>
		<th rowspan="3">
			<?php the_webcomic(); ?>
			<?php the_title(); ?>
		</th>
	</tr>
	<tr>
		<td><?php webcomic_print_form( 'domestic', 'Buy a print (domestic orders)' ); ?></td>
	</tr>
	<tr>
		<td><?php webcomic_print_form( 'domestic', 'Buy a print (international orders)' ); ?></td>
	</tr>
	<tr>
		<td><?php webcomic_print_form( 'domestic', 'Buy the one-of-a-kind original print!' ); ?></td>
	</tr>
</td>

<?php the_footer(); ?>
```

## Transcripts

```
transcripts-{$collectionID}.php || transcripts.php
```

Handles the display of Webcomic transcripts, similar to <a href="//codex.wordpress.org/Theme_Development#Comments_.28comments.php.29" target="_blank">WordPress' own Comments template</a>. This template is useful for displaying transcripts related to the current webcomic, as wella s providing a transcription form for user-submitted transcripts.

Themes must provide their own transcripts template if they are not using [[integration|Configuring]].

### Example

```php
<?php
global $post;

if ( $transcripts = get_webcomic_transcripts() ) {
	?>
	<h3 id="webcomic-transcripts"><?php sprintf( '%s Transcripts', the_title( '', '', false ) ); ?></h3>
	<?php foreach ( $transcripts as $post ) { setup_postdata( $post ); ?>
	<div class="webcomic-transcript-content"><?php the_content(); ?></div>
	<div class="webcomic-transcript-meta"><?php printf( 'Transcribed by %s%s', WebcomicTag::get_webcomic_transcript_authors(), WebcomicTag::get_the_webcomic_transcript_term_list( 0, 'webcomic_language', ' in ', ', ', '' ); ?></div>
	<?php wp_reset_postdata(); }
}

if ( webcomic_transcripts_open() ) {
	if ( have_webcomic_transcripts( true ) and $transcripts = get_webcomic_transcripts( true ) ) {
		foreach ( $transcripts as $transcript ) {
			webcomic_transcript_form( array(), $transcript );
		}
	}
	
	webcomic_transcript_form();
}
```

## Role Restricted

```
role-restricted-{$collectionID}.php || role-restricted.php || restricted-{$collectionID}.php || restricted.php
```

Handles the display of Webcomic content restricted by user role. This template is useful for controlling how warnings and errors are displayed when a user with an indeterminate or inappropriate role attempts to view role-restricted content.

If no restricted template can be found Webcomic will display a generic message using <a href="//codex.wordpress.org/Function_Reference/wp_die" target="_blank">wp_die</a>.

### Example

```php
<?php get_header(); ?>

<?php if ( is_user_logged_in() ) { ?>
	<p>You don't have permission to view this content.</p>
<?php } else { ?>
	<p>Please <a href="<?php echo wp_login_url( get_permalink() ) ); ?>">login</a> to view this content.</p>
<?php }?>

<?php get_footer(); ?>
```

## Age Restricted

```
age-restricted-{$collectionID}.php || age-restricted.php || restricted-{$collectionID}.php || restricted.php
```

Handles the display of Webcomic content restricted by user age. This template is useful for controlling how warnings and errors are displayed when a user with an indeterminate or inappropriate age attempts to view age-restricted content.

If no restricted template can be found Webcomic will display a generic message using <a href="//codex.wordpress.org/Function_Reference/wp_die" target="_blank">wp_die</a>.

### Example

```php
<?php get_header(); ?>

<?php if ( false === verify_webcomic_age() ) { ?>
	<p>You don't have permission to view this content.</p>
<?php } else { ?>
	<p>Please verify your age to view this content:</p>
	<form method="post">
		<label>Birthday <input type="date" name="webcomic_birthday"></label><input type="submit">
	</form>
<?php }?>

<?php get_footer(); ?>
```

## Dynamic

```
dynamic-{$containerID}-{$collectionID}.php || dynamic-{$containerID}.php || dynamic-{$collectionID}.php || dynamic.php
```

Handles the display of dynamically-loaded Webcomic content when using [[Dynamic Navigation]]. This template will be loaded into a webcomic container in an existing page, but the template itself functions similarly to a WordPress single post template. Only the part of the page that is being loaded dynamically should be included in this template; this will usually include, at a minimum, the webcomic image and related navigation.

If no dynamic template can be found Webcomic will use the bundled template found at [`-/php/integrate/dynamic.php`](//github.com/mgsisk/webcomic/blob/master/-/php/integrate/dynamic.php).

### Example

```php
<div class="integrated-webcomic">
	<nav class="webcomic-above"><?php first_webcomic_link(); previous_webcomic_link(); random_webcomic_link(); next_webcomic_link(); last_webcomic_link(); ?></nav><!-- .webcomic-above -->
	<div class="webcomic-img"><?php the_webcomic( 'full', 'next' ); ?></div><!-- .webcomic-img -->
	<nav class="webcomic-below"><?php first_webcomic_link(); previous_webcomic_link(); random_webcomic_link(); next_webcomic_link(); last_webcomic_link(); ?></nav><!-- .webcomic-below -->
</div><!-- .integrated-webcomic -->
<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
	<header class="entry-header">
		<h1 class="entry-title"><a href="<?php the_permalink(); ?>" title="<?php printf( esc_attr__( 'Permalink to %s', 'webcomic' ), the_title_attribute( 'echo=0' ) ); ?>" rel="bookmark"><?php the_title(); ?></a></h1><!-- .entry-title -->
		
		<?php if ( comments_open() and !post_password_required() ) { ?>
		<div class="comments-link">
			<?php comments_popup_link( 0, 1, '%' ); ?>
		</div><!-- .comments-link -->
		<?php } ?>
	</header><!-- .entry-header -->
	
	<div class="entry-content">
		<?php the_content(); wp_link_pages(); ?>
	</div><!-- .entry-content -->
	
	<footer class="entry-meta">
	<?php 
		the_webcomic_collection();
		the_webcomic_storylines( '<span class="sep"> || </span>' );
		the_webcomic_characters( '<span class="sep"> || </span>' );
		
		if ( comments_open() ) { ?>
		<span class="sep"> || </span><span class="comments-link"><?php comments_popup_link(); ?></span>
		<?php }
		
		edit_post_link( __( 'Edit', 'webcomic' ), '<span class="edit-link">', '</span>' );
	?>
	</footer><!-- .entry-meta -->
</article><!-- #post-<?php the_ID(); ?> -->
```

## Integrate - Loop Start

```
loop_start-{$collectionID}.php || loop_start.php
```

Handles the display of Webcomic content when a main loop begins. This is useful for displaying webcomics on the home page or on single webcomic pages or additional storyline or character archive information. You can use <a href="//codex.wordpress.org/Conditional_Tags" target="_blank">conditional tags</a> to differentiate one page from another and display content appropriately.

If no loop start template can be found Webcomic will use the bundled template found at [`-/php/integrate/loop_start.php`](//github.com/mgsisk/webcomic/blob/master/-/php/integrate/loop_start.php).

### Example

```php
<?php if ( !is_feed() ) { ?>
	<style scoped>.webcomic-img img{height:auto;max-width:100%}</style>
<?php } ?>
<?php if ( is_front_page() ) { ?>
	<div data-webcomic-container="integrated">
		<div class="integrated-webcomic">
			<nav class="webcomic-above"><?php first_webcomic_link(); previous_webcomic_link(); random_webcomic_link(); next_webcomic_link(); last_webcomic_link(); ?></nav><!-- .webcomic-above -->
			<div class="webcomic-img"><?php the_webcomic( 'full', 'next' ); ?></div><!-- .webcomic-img -->
			<nav class="webcomic-below"><?php first_webcomic_link(); previous_webcomic_link(); random_webcomic_link(); next_webcomic_link(); last_webcomic_link(); ?></nav><!-- .webcomic-below -->
		</div><!-- .integrated-webcomic -->
		<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
			<header class="entry-header">
				<h1 class="entry-title"><a href="<?php the_permalink(); ?>" title="<?php printf( esc_attr__( 'Permalink to %s', 'webcomic' ), the_title_attribute( 'echo=0' ) ); ?>" rel="bookmark"><?php the_title(); ?></a></h1><!-- .entry-title -->
				
				<?php if ( comments_open() and !post_password_required() ) { ?>
				<div class="comments-link">
					<?php comments_popup_link( 0, 1, '%' ); ?>
				</div><!-- .comments-link -->
				<?php } ?>
			</header><!-- .entry-header -->
			
			<div class="entry-content">
				<?php the_content(); wp_link_pages(); ?>
			</div><!-- .entry-content -->
			
			<footer class="entry-meta">
			<?php
				the_webcomic_collection();
				the_webcomic_storylines( '<span class="sep"> | </span>' );
				the_webcomic_characters( '<span class="sep"> | </span>' );
				
				if ( comments_open() ) { ?>
				<span class="sep"> | </span><span class="comments-link"><?php comments_popup_link(); ?></span>
				<?php }
				
				edit_post_link( __( 'Edit', 'webcomic' ), '<span class="edit-link">', '</span>' );
			?>
			</footer><!-- .entry-meta -->
		</article><!-- #post-<?php the_ID(); ?> -->
	</div>
<?php } elseif ( is_webcomic() ) { ?>
	<div class="integrated-webcomic">
		<nav class="webcomic-above"><?php first_webcomic_link(); previous_webcomic_link(); random_webcomic_link(); next_webcomic_link(); last_webcomic_link(); ?></nav><!-- .webcomic-above -->
		<div class="webcomic-img"><?php the_webcomic( 'full', 'next' ); ?></div><!-- .webcomic-img -->
		<nav class="webcomic-below"><?php first_webcomic_link(); previous_webcomic_link(); random_webcomic_link(); next_webcomic_link(); last_webcomic_link(); ?></nav><!-- .webcomic-below -->
	</div><!-- .integrated-webcomic -->
<?php } elseif ( is_webcomic_archive() ) { ?>
	<h2 class="webcomic-collection-title"><?php webcomic_collection_title(); ?></h2><!-- .webcomic-collection-title -->
	<div class="webcomic-img webcomic-collection-poster"><?php webcomic_collection_poster(); ?></div><!-- .webcomic-collection-poster -->
	<div class="webcomic-collection-description"><?php webcomic_collection_description(); ?></div><!-- .webcomic-collection-description -->
<?php } elseif ( is_webcomic_storyline() ) { ?>
	<h2 class="webcomic-storyline-title"><?php webcomic_storyline_title(); ?></h2><!-- .webcomic-storyline-title -->
	<div class="webcomic-img webcomic-storyline-cover"><?php webcomic_storyline_cover(); ?></div><!-- .webcomic-storyline-cover -->
	<div class="webcomic-storyline-description"><?php webcomic_storyline_description(); ?></div><!-- .webcomic-storyline-description -->
	<nav class="webcomic-storyline"><?php first_webcomic_storyline_link(); previous_webcomic_storyline_link(); random_webcomic_storyline_link(); next_webcomic_storyline_link(); last_webcomic_storyline_link(); ?></nav><!-- .webcomic-storyline -->
<?php } elseif ( is_webcomic_character() ) { ?>
	<h2 class="webcomic-character-title"><?php webcomic_character_title(); ?></h2><!-- .webcomic-character-title -->
	<div class="webcomic-img webcomic-character-avatar"><?php webcomic_character_avatar(); ?></div><!-- .webcomic-character-avatar -->
	<div class="webcomic-character-description"><?php webcomic_character_description(); ?></div><!-- .webcomic-character-description -->
	<nav class="webcomic-character"><?php first_webcomic_character_link(); previous_webcomic_character_link(); random_webcomic_character_link(); next_webcomic_character_link(); last_webcomic_character_link(); ?></nav><!-- .webcomic-character -->
<?php }
```

## Integrate - Loop End

```
loop_end-{$collectionID}.php || loop_end.php
```

Handles the display of Webcomic content when a main loop ends. This is useful for displaying additional webcomic information, generally near the bottom of the page. You can use <a href="//codex.wordpress.org/Conditional_Tags" target="_blank">conditional tags</a> to differentiate one page from another and display content appropriately.

If no loop start template can be found Webcomic will use the bundled template found at [`-/php/integrate/loop_end.php`](//github.com/mgsisk/webcomic/blob/master/-/php/integrate/loop_end.php).

### Example

```php
<?php
if ( is_webcomic() ) {
	global $post;
	
	if ( $transcripts = get_webcomic_transcripts() ) {
		?>
		<h3 id="webcomic-transcripts"><?php sprintf( __( '%s Transcripts', 'webcomic' ), the_title( '', '', false ) ); ?></h3>
		<?php foreach ( $transcripts as $post ) { setup_postdata( $post ); ?>
		<div class="webcomic-transcript-content"><?php the_content(); ?></div>
		<div class="webcomic-transcript-meta"><?php printf( __( 'Transcribed by %s%s', 'webcomic' ), WebcomicTag::get_webcomic_transcript_authors(), WebcomicTag::get_the_webcomic_transcript_term_list( 0, 'webcomic_language', __( ' in ', 'webcomic' ), __( ', ', 'webcomic' ), __( '', 'webcomic' ) ) ); ?></div>
		<?php wp_reset_postdata(); }
	}
	
	if ( webcomic_transcripts_open() ) {
		if ( have_webcomic_transcripts( true ) and $transcripts = get_webcomic_transcripts( true ) ) {
			foreach ( $transcripts as $transcript ) {
				webcomic_transcript_form( array(), $transcript );
			}
		}
		
		webcomic_transcript_form();
	}	
}
```

## Integrate - The Content

```
the_content-{$collectionID}.php || the_content.php
```

Handles the display of Webcomic content for individual posts. This is useful for appending or prepending additional Webcomic information to the post content. Content must be assigned to the `$prepend` or `$append` variables to display additional content above or below the normal post content (direct output may cause errors).

If no content template can be found Webcomic will use the bundled template found at [`-/php/integrate/the_content.php`](//github.com/mgsisk/webcomic/blob/master/-/php/integrate/the_content.php).

### Example

```php
<?php
if ( is_webcomic() ) {
	global $post;
	
	if ( webcomic_prints_available() ) {
		$prints   = array();
		$prints[] = WebcomicTag::webcomic_print_form( 'domestic', sprintf( __( '%s%s%%total Domestic', 'webcomic' ), __( '%dec.', 'webcomic' ), __( '%sep,', 'webcomic' ) ) );
		$prints[] = WebcomicTag::webcomic_print_form( 'international', sprintf( __( '%s%s%%total International', 'webcomic' ), __( '%dec.', 'webcomic' ), __( '%sep,', 'webcomic' ) ) );
		
		if ( webcomic_prints_available( 'original' ) ) {
			$prints[] = WebcomicTag::webcomic_print_form( 'original', sprintf( __( '%s%s%%total Original', 'webcomic' ), __( '%dec.', 'webcomic' ), __( '%sep,', 'webcomic' ) ) );
		}
		
		if ( '_cart' === self::$config[ 'collections' ][ $post->post_type ][ 'commerce' ][ 'method' ] ) {
			$prints[] = WebcomicTag::webcomic_print_form( 'cart' );
		}
		
		$append .= sprintf( '<div class="webcomic-prints"><style scoped>.webcomic-prints form{display:inline}</style><h2>%s</h2><div>%s</div></div><!-- .webcomic-prints -->', __( 'Prints', 'webcomic' ), join( "\n", $prints ) );
	}
	
	$append .= WebcomicTag::webcomic_collection_link( '<div class="webcomic-collection">%link</div><!-- .webcomic-collection -->', '%title' );
	$append .= WebcomicTag::get_the_webcomic_term_list( $post->ID, 'storyline', sprintf( '<div class="webcomic-storylines"><b>%s</b>', __( 'Part of ', 'webcomic' ) ), ', ', '</div><!-- .webcomic-storylines -->' );
	$append .= WebcomicTag::get_the_webcomic_term_list( $post->ID, 'character', sprintf( '<div class="webcomic-characters"><b>%s</b>', __( 'Featuring ', 'webcomic' ) ), ', ', '</div><!-- .webcomic-characters -->' );
	$append .= WebcomicTag::webcomic_dropdown_transcript_terms( array( 'before' => '<div class="webcomic-transcript-languages">', 'sep' => __( ' || ', 'webcomic' ), 'after' => '</div><!-- .webcomic-transcript-languages-->', 'show_option_all' => __( '- Transcript Language -', 'webcomic' ), 'taxonomy' => 'webcomic_language' ) );
} else if ( is_webcomic_archive() or is_webcomic_storyline() or is_webcomic_character() or is_search() ) {
	$prepend = sprintf( '<div class="integrated-webcomic"><div class="webcomic-img">%s</div><!-- .webcomic-img --></div><!-- .integrated-webcomic -->', WebcomicTag::the_webcomic( 'medium', 'self' ) );
}
```

## Integrate - The Excerpt

```
the_excerpt-{$collectionID}.php || the_excerpt.php
```

Handles the display of Webcomic content for individual posts. This is useful for appending or prepending additional Webcomic information to the post excerpt. Content must be assigned to the `$prepend` or `$append` variables to display additional content above or below the normal post excerpt (direct output may cause errors).

If no excerpt template can be found Webcomic will use the bundled template found at [`-/php/integrate/the_excerpt.php`](//github.com/mgsisk/webcomic/blob/master/-/php/integrate/the_excerpt.php).

### Example

```php
<?php
$prepend = sprintf( '<div class="integrated-webcomic"><div class="webcomic-img">%s</div><!-- .webcomic-img --></div><!-- .integrated-webcomic -->', WebcomicTag::the_webcomic( 'medium', 'self' ) );
```