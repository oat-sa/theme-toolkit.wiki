<!--
tags:
    - "Theme Toolkit: Setup"
-->

To use your own style sheets you will need a TAO extension. [This article](https://hub.taocloud.org/articles/tag/how-to-make-a-new-extension-3-0-v2) explains how to create one - or if you have one for other reasons, you can use that one too. 

Download the toolkit and place the `scss` code in the `view` directory of your extension. Your file structure should now look like this:

* views/scss/themes
	* `_common` - code shared by item- and platform	themes
	* `items` - everything for item themes
		* `_common` code shared by all item themes
			* `inc` include files
				* `interactions` interaction specific code
		* `theme-template` boilerplate code	
	* `platform` - everything for platform themes
		* `_common` code shared by all platform themes
			* `inc` include files
		* `theme-template` boilerplate code	

In the `install/php` section of your extension manifest register the `SetItemThemes` and/or the `SetPlatformTheme` classes, depending on which part of the styles you wish to modify. 

```php
	\oat\<my-extension>\scripts\install\SetItemThemes::class,
	\oat\<my-extension>\scripts\install\SetPlatformTheme::class, 
``` 

Copy the two class templates from the directory `code` to `/<my-extension>/install` and configure them. If TAO is already installed you will need to increase the version of `manifest.php` and register the new styles in '/scripts/update/Updater.php'. Provided you don't unregister or rename any theme the code for the updater is as follows:

```php
	if ($this->isVersion('x.x.x')) {

	    // platform theme
	    $setPlatformTheme = new SetPlatformTheme();
	    $setPlatformTheme([]);

	    // item themes
	    $setItemTheme = new SetItemThemes();
	    $setItemTheme([]);

	    $this->setVersion('x.y.x');
	}
```

Refer to `taoQtiItem/model/themes/ItemThemeInstaller.php` in your TAO installation for a more detailed set of code examples.

If this is an update rather than a new installation run `php tao/scripts/taoUpdate.php` to register your themes.