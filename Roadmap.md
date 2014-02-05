### What is the Focus?
- Timber consistently organizes WordPress template functions to make theme development easier. Through this API wrapper, developers can integrate template languages like Twig (or in the future: HAML, Jade, etc.) and other features to make Theme development more closely resemble the experience of assembling a Ruby on Rails application.

is an API wrapper for WordPress templating functions to sensibly and consistenly organize  for the purposes of writing themeste. Through this API, it's easy to integrate template languages like Twig (or in the future, possibly HAML, Jade, etc.)

### Proposed Structure
```

# Timber/
	Objects/
		TimberCore -
		- TimberPost
			- TimberImage
		- TimberTerm
		- TimberUser
		- TimberMenu/
			- TimberMenuItem
		- TimberSite/
			- TimberTheme

	Collections/
		TimberCollection -
			- TimberPagination
			- TimberArchives
		- TimberTaxonomy
		- TimberTermsCollection
		- TimberPostsCollection
		- TimberUsersCollection

	Helpers/
		- TimberHelper
		- TimberImageHelper
		- TimberCollectionHelper

## TimberTemplate/
	TimberRenderer
	TimberLoader

## TimberRouter/
	-php-router library

## TimberDebugBar
```