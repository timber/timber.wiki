<a href="http://imgur.com/gy169Po"><img src="http://i.imgur.com/gy169Po.jpg" title="Hosted by imgur.com"/></a>

## PHP file basics
Before sending data to the `.twig` file (where the fun happens), you need to setup the page's data inside of your normal theme files (like `index.php`, `single.php`, `archive.php`, etc.)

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
	<img src="{{post.thumbnail.src | default(bloginfo('stylesheet_directory')~'/images/thumbnail-default.jpg')" />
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
	{% endfor %}
	{% if !posts|length %}
		<li>Sorry, no posts matched your criteria</li>
	{% endif% }
</ul>
```

### Including files

```html
{% include 'my-map.twig' %}
```

If you need to include via a function (like `wp_head` or `wp_footer`):

```html
{{function('wp_footer')}}
```

## Documentation

Check out the complete [Twig Documentation](http://three.laravel.com/docs/views/templating) for more examples.


## Contributing

Pull requests are highly appreciated. Feel free to report a bug, typo, enhancement or a feature you want to add to the plugin.


## Notes
* [Boston WordPress Meetup Talk](wiki/Presentation)
* [[Unit Testing]]

### Index

##### Timber
- [Timber::get_context](wiki/Timber-docs/#get_context)
Get the starter object to build a template in PHP
- [Timber::get_posts](wiki/Timber-docs/#get_posts)
Get an array of [TimberPosts](wiki/TimberPost)
- [Timber::get_post](wiki/Timber-docs/#get_post)
Get a WordPress Post as a [TimberPost](wiki/TimberPost)
- [Timber::get_sidebar](wiki/Timber-docs/#get_sidebar)
Get a sidebar and display it
- [Timber::render](wiki/Timber-docs/#render)
Render out a template into HTML
