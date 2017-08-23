⚠️⚠️⚠️

**This page is deprecated! Check out the the [Timber\Site](https://timber.github.io/docs/reference/timber-site/) reference in the official documentation.**

⚠️⚠️⚠️

- [Overview](TimberSite#overview)
- [Initialize](TimberSite#initialize)
- [Properties](TimberSite#properties)
- [Methods](TimberSite#methods)

### Overview
This is used throughout Timber to represent information about your WordPress site. Think of it as a replacement for a lot of the `bloginfo` things you might be used to calling. For example, to formulate a title tag, you can do...

```html
<head>
	<title>{{site.name}} - {{site.description}}</title>
</head>
```

### Initialize

You can get the site object (or the current site object in WPMU), by calling the following in PHP:

```php
$site = new TimberSite();
print_r($site); //this output a print_r on the site object
```

It also comes with the default Timber context object:

```php
$context = Timber::get_context();
print_r($context['site']); //this output a print_r on the site object
```

### Properties
In your `.twig` file you would reference these as `{{site.name}}`, etc.
```
name				// Name of the site, same as bloginfo('name')
title 				// Alias for name, same as bloginfo('name')
description			// Description for site, same as bloginfo('description')
url					// same as bloginfo('url')
language			// same as bloginfo('language');
charset				// same as bloginfo('charset');
pingback_url		// same as bloginfo('pingback_url')
language_attributes // same as language_attributes();
```

##### WordPress Multisite
When in multisite mode, you also get:

```
id			// numeric ID of the site
```
