### What is the Mission?
- Timber consistently organizes WordPress template functions to make theme development easier. Through this API wrapper, developers can integrate template languages like Twig (or in the future: HAML, Jade, etc.) and other features to make WordPress Theme development as sophisticated as any web development toolset (for example, RoR, Node, Django, Laravel).

### Current Values for Timber 1.0
Timber is a tool for developers who want to translate their HTML into high-quality WordPress themes through an intuitive, consistent and fully-accessible interface.

* **Intuitive:** The API is written to be user-centric around a programmer's expectations.
* **Consistent:** All WordPress objects can be accessed through polymorphic properties like slug, ID and name.
* **Accessible:** No black boxes. Every effort is made so the developer has access to 100% of their HTML.

### (Proposed) goals for Timber 2.0
- **Clean re-write.** We might end-up copying-and-pasting large amounts of code, but we should use this opportunity to "start clean".

- **Keep Performance Overhead Low** As we build from the ground-up, we should keep a careful eye on resource usage. Functions/methods that consume resources (additional queries for example) should at best be avoided, or at worst be documented with that method so we can track potential costly functions.

- **Separate modules.** While I love the router, I see it as an optional add-on to Timber; not an essential part of the code. Even Twig should be separated to make the API layer more robust and operational with traditional WordPress themeing or another Template Engine

- **Implement PHP best practices** PSR-0? PSR-4? Composer. These modern PHP efficiencies should be a part of the equation from the get-go.

### Proposed Structure
This is a sketch right now, but trying to establish some map of all the muck that we have to wrangle.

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