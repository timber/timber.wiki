# _[Here is a link](http://timber.github.io/timber/) to the new documentation. This wiki is out of date and no longer maintained._

<a href="http://imgur.com/gy169Po"><img src="http://i.imgur.com/gy169Po.jpg" title="Hosted by imgur.com"/></a>

## PHP file basics
Before sending WordPress data to the `.twig` file (where the fun happens), you must set up the page's data inside of your normal theme files (like `index.php`, `single.php`, `archive.php`, etc.). Instead of holding your HTML, these now become configuration files for corresponding .twig templates.

```php
$data = Timber::get_context();
$data['posts'] = Timber::get_posts();
$data['foo'] = 'bar';
Timber::render('index.twig', $data);
```

## Twig Basics

This is where the good stuff happens.


### Echo/print arbitrary variables

**Normal**
```php
<?php echo $foo ?>
```

**Twig**
```html
{{ foo }}
```


### Echo/print properties / methods of a WordPress Post

**Normal**
```php
<?php the_title() ?>
```

**Twig**
```html
{{ post.title }}
```


### If statement

**Normal**
```php
<?php if( has_post_thumbnail() ) : ?>
	<?php the_post_thumbnail() ?>
<?php else: ?>
	<img src="<?php bloginfo( 'stylesheet_directory' ) ?>/images/thumbnail-default.jpg" />
<?php endif; ?>
```

**Twig**
```html

{% if post.thumbnail %}
<img src="{{post.thumbnail.src | default(bloginfo('stylesheet_directory')~'/images/thumbnail-default.jpg') }}" />
{% endif %}

```


### WordPress loop
**Normal**
```php

<ul>
<?php $query = new WP_Query( array( 'post_type' => 'post' ) ); ?>
<?php if ( $query->have_posts() ) : ?>
	<?php while ( $query->have_posts() ) : $query->the_post(); ?>
	<li><a href="<?php the_permalink() ?>"> <?php the_title() ?> </a></li>
	<?php endwhile; ?>
<?php else : ?>
	<li><?php _e( 'Sorry, no posts matched your criteria.' ) ?></li>
<?php endif; wp_reset_postdata(); ?>
</ul>
```

**Twig.** WordPress specific snippet
```php
<ul>
	{% for post in posts %}
		<li><a href="{{ post.permalink }}">{{ post.title }}</a></li>
	{% else %}
		<li>Sorry, no posts matched your criteria</li>
	{% endfor %}
</ul>
```


### Including files

```html
{% include 'my-map.twig' %}
```


### Including PHP or WordPress functions

If you need to include functions like `wp_head` or `wp_footer`:

```html
{{ function('wp_footer') }}
```

See ["Integrate With Wordpress"](https://github.com/jarednova/timber/wiki/WP-Integration) for more advanced usage.


## Documentation

Check out the complete [Twig Documentation](http://twig.sensiolabs.org/documentation) for more examples.


## Contributing

Here are ways to get involved:

1. [Star](https://github.com/jarednova/timber/stargazers) the project!
2. Answer questions that come through [GitHub issues](https://github.com/jarednova/timber/issues?state=open)
3. [Report a bug](https://github.com/jarednova/timber/issues/new) that you find
4. Share a [theme](https://github.com/Upstatement/blades) you've built with Timber. This helps transfer knowledge about best practices, etc. _Add it to the [Showcase list](https://github.com/jarednova/timber/wiki/Showcase)_
5. Tweet and [blog](http://www.oomphinc.com/blog/2013-10/php-templating-wordpress/#post-content) about the advantages (and criticisms) of the project and Twig
6. Browse [contrib opportunities](https://github.com/jarednova/timber/issues?labels=contrib-opportunity&page=1&state=open) for areas of WordPress/PHP/code you know well to consider, build or document.


#### Pull Requests

Pull requests are highly appreciated. More than fifty people have written parts of Timber (so far). Here are some guidelines to help:

1. **Solve a problem** Features are great, but even better is cleaning-up and fixing issues in the code that you discover.
2. **Write tests** This helps preserve functionality as the codebase grows and demonstrates how your change affects the code.
3. **Small > big** Better to have a few small PRs that address specific parts of the code, than one big PR that jumps all over. 
4. **Comply with standards** We follow [WordPress coding standards](https://make.wordpress.org/core/handbook/coding-standards/php/) -- which sometimes deviate from [PSR-2](http://www.php-fig.org/psr/psr-2/) and others.
