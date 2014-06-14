After about a year of active development, it's appropriate to give Timber a 1.0 release, why?

- The API has stabalized, a minimum number of breaking changes have been introudced. The vast majority have been minor ones.
- Test coverage exists over 50% of the code
- Timber is in use by hundreds of sites
- Other projects are now using Timber as the underlying layer for template
- The GitHub and WP.org channels have solidified as the dev/distribution channels

However, before 1.0 there are several things that need to be completed

- [ ] Update Starter Theme with best practicies (@ricwa230)
	- _Consider moving starter theme's official home into its own repo, with linkage back to main Timber_
- [ ] Request the [Timber page](http://wordpress.org/plugins/timber/) from the WP.org admins
- [x] Launch new project homepage with updated logo
- [ ] Ensure that all classes have at least "medium" coverage (35%)
- [ ] Consider seperating Routes into its own repo, with support in Timber
- [ ] Audit objects for universal use of magic methods, meta, id, name, title, slug (etc.)
- [ ] Create a 1.0 upgrade guide noting deprecated funcitons/properties
- [ ] Remove deprecated functions
- [ ] Name Spacing
- [ ] Reduce clutter of main Timber class, implement TimberPostGetter for getting stuff
- [ ] Resolve Partial Ineratance
> Re:namespacing & autoloading: yes! Yes! Yes! :) This is also a good occasion to think about the problem of partial inheritance: make it easier to extend Timber objects, without having to extend the lot. Eg. if you want to extend TimberPost, but not TimberImage, you still have to extend TimberImage and set TimberImage::$post_class to 'MyTheme\Post', because otherwise you'll end up with an ordinary TimberPost instead of your own postclass when you call TimberImage::get_parent. [@mgmartel on #161](https://github.com/jarednova/timber/issues/161#issuecomment-35796577)

- [ ] Implementation of WordPress coding standards (http://make.wordpress.org/core/handbook/coding-standards/php/) where appropriate.

- [x] Autoloading classs
> First of all, yes the autoloading. I of course use composer for dev dependencis, but I also use it for auto loading my own code. So first I had to figure out how to auto load Timber using composer. It wasn't so hard but it would be nice to be able to just pull it down with composer and just rock'n roll. Not having to configure the auto loading in the composer.json manually. [@ricwa230 #161](https://github.com/jarednova/timber/issues/161#issuecomment-44223140)

- [ ] Review global vars and functions
> I work hard to get rid of all global vars/functions and hideous name spacing. By encapsulating everything in a singelton class for my theme. Then it feels little sad the Timber is written so that it creates global stuff, but I understand why. [@ricwa230 #161](https://github.com/jarednova/timber/issues/161#issuecomment-44223140)

- [ ] Figure out a better way to manage context objects
- [ ] Examine Parent/Child theme twig inheratance
> It's impossible to override twig-templates in child themes. Maybe it's a bug that have been fixed. But last time I did a Parent-Child theme I had to do it. [@ricwa203 #161](https://github.com/jarednova/timber/issues/161#issuecomment-44223140)

```php
	\Timber::$locations = array(
    get_stylesheet_directory() . '/views',
    get_template_directory() . '/views',
    get_stylesheet_directory() . '/widgetviews',
    get_template_directory() . '/widgetviews'
	);
```

- [ ] Examine and document widget rendering
  _It keeps coming up like in the comment below:_
> You can also see that I specify a second folder for widget views. That's how I utilize Timber for custom widgets. Then I have a base class for all my Timber based plugins that uses this second template dir to render widgets and widget forms using Timber::render(). How this should be done is not covered in the starter theme either. It would be great with some plugin best practice and example classes that use Timber to render widgets. [@ricwa203 #161](https://github.com/jarednova/timber/issues/161#issuecomment-44223140)

- [ ] Solidify best practicies
> Make it more opinionated and teach the WP community to embrace MVC and true OOP. I think this at least should be the case for the code you/we write. All the rest of the WP code we can't do so much about, but with some best practice it will suck a lot less! ;-) Any thoughts about providing some base classes for themes and widgets? [@ricwa203 #161](https://github.com/jarednova/timber/issues/161#issuecomment-44223140)
