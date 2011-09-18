Once you've confirmed with your web host that you're working with PHP5 and have the [latest version of WordPress](http://wordpress.org/download/) up and running you can install Webcomic from the **Install Plugins** page. Just do a search for "webcomic" and the first result should be the one you're looking for.

## Manual Installation

If you can't use the Install Plugins page or would like to use Webcomic as a special multisite plugin follow these steps:

1. Download the latest version of Webcomic from http://wordpress.org/extend/plugins/webcomic
2. Extract and upload the webcomic directory to the WordPress plugins directory, `/wp-content/plugins`. If you'd like to use Webcomic as a special multisite plugin upload the contents of the webcomic directory to the `/wp-content/mu-plugins` directory (you may have to create this directory).
3. Activate Webcomic from the **Manage Plugins** page. This step is unnecessary if you've installed Webcomic as a network plugin.

## Upgrading

WordPress should alert you to any new Webcomic releases and take care of the upgrade process for you. Always be sure to check the release notes before upgrading for important information. If automatic upgrading does not work for you the manual installation steps above can be used to upgrade Webcomic.

## [Upgrading from Webcomic 1 or Webcomic 2 &rArr;](http://vimeo.com/12500716)

Direct upgrades from Webcomic 1 to Webcomic 3 are not supported. You should upgrade to Webcomic 2 prior to upgrading to Webcomic 3.

If you're upgrading from Webcomic 2, you will be prompted to run the Upgrade Webcomic tool after installing Webcomic 3. The Upgrade Webcomic tool will perform the following steps:

1. Transfer your existing settings.
2. Convert any existing "comic posts" to webcomics.
3. Convert any existing series to collections.
4. Convert any existing volumes to storylines.
5. Convert any existing chapters to storylines.
6. Remove any old settings, metadata, series, volumes, and chapters left over after the upgrade.

Please backup your data before beginning the upgrade process. Upgrading should only take a few minutes; the upgrade process is split into steps to reduce the risk of errors. Once started, you should continue with each successive step and not attempt to cancel the process, even if you think an error has occurred.

After upgrading, you sill still need to:

- Move your existing webcomic files to their new location in the /wp-content/webcomic directory.
- Update your theme with Webcomic 3's new widgets and template tags, or try one of the new official Webcomic-ready themes.