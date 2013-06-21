### Watch the [Getting Started Lesson on YouTube](http://www.youtube.com/watch?v=_y3VFE1JogQ)

## Download Timber + Twig

#### 1) Navigate to your WordPress plugins directory
	cd ~/Sites/mywordpress/wp-content/plugins

#### 2) Use git to grab the repo
	git clone --recursive git@github.com:jarednova/timber.git

This is important! **--recursive** is needed so that the **Twig** submodule is also downloaded. Having trouble with the recursive stuff? Skip to step #4 to download Twig.

#### 3) Don't know git?
That's cool, you should, but developer lectures are lame. Grab the zip and stick it in the plugins directory (so **timber** lives in the same folder as other plugins you may have). You should also rename it to "timber-framework" or you'll get an incorrect upgrade warning from WordPress.

#### 4) Don't know git? (part 2)
We'll also need to grab [Twig](https://github.com/fabpot/Twig). Download the zip and replace the Twig folder inside of timber (please note: cAsE sEnSeTiVe). Confirm this file structure:
	
	/wp-content/plugins/timber-framework/Twig/composer.json
	/wp-content/plugins/timber-framework/Twig/lib

## Use the starter theme
You can also [[use Timber in an existing theme]].

#### Navigate to your WordPress themes directory
Like where twentyeleven and twentytwelve live. Timber will live at the same level.

	/wp-content/themes	/twentyeleven
						/twentytwelve
						/timber-starter-theme

You should now have

	/wp-content/themes/timber-starter-theme
	
Feel free to rename this to something ... cool

### Activate Timber
It will be in wp-admin/plugins.php

### Select your theme in WordPress
Use the **timber-starter-theme** theme from the step above.

## Your first Timber project
### Let's start with your single post
Find this file:
	
	wp-content/themes/[timber-starter-theme]/views/single.twig

Brilliant! Open it up.

```html
{% extends "base.twig" %}
{% block content %}
	<div class="content-wrapper">
		<article class="post-type-{{post.post_type}}" id="post-{{ID}}">
			<section class="article-content">
				<h1 class="article-h1">{{post.post_title}}</h1>
				<h2 class="article-h2">{{post.subtitle}}</h2>
				<p class="blog-author"><span>By</span> {{ post.author.name }} <span>&bull;</span> {{ post.display_date }}</p>
				{{post.post_content|wpautop|raw}}
			</section>
		</article>
	</div> <!-- /content-wrapper -->
{% endblock %}
```	

#### This is the fun part. 
```php	
<h1 class="article-h1">{{post.post_title}}</h1>
```
This is now how we now call stuff from the WordPress API. Instaed of this familiar face:
```php	
<h1 class="article-h1"><?php the_title(); ?></h1>
```
This is how WordPress wants you to interact with its API. Which sucks. Because soon you get things like:
```php
<h1 class="article-h1"><a href="<?php get_permalink(); ?>"><?php the_title(); ?></a></h1>
```
Okay, not _too_ terrible, but doesn't this (Timber) way look so much nicer:
```php	
<h1 class="article-h1"><a href="{{post.permalink}}">{{post.post_title}}</a></h1>
```	
It gets better. Let's explain some other concepts.
```php
{% extends "base.twig" %}
```
This means that **single.twig** is using **base.twig** as its parent template. That's why you don't see any ```<head>```, ```<header>```, or ```<footer>``` tags, those site-wide (usually) things are all controlled in base.twig. If they're not? no prob, you can make single extend **base-single.twig** or just include _all_ the markup inside of single.twig.
```php
{% block content %} / {% endblock %}
```
If you were to peak into **base.twig** you would see a matching set of ```{% block content %} / {% endblock %}``` tags. **single.twig** is replacing the content of base's ```{% block content %}``` with its own.

Yeah baby!

### Loop / Index page

Let's crack open **index.php** and see what's inside:

```php
$context = Timber::get_context();
$context['posts'] = Timber::get_posts();
Timber::render('index.twig', $context);
```
This is where we are going to handle the logic that powers our index file. Let's go step-by-step

#### Get the starter
```php
$context = Timber::get_context();
```
This is going to return an object with a lot of the common things we need across the site. Things like your nav, wp_head and wp_footer you'll want to start with each time (even if you over-write them later). You can do a ```print_r($context);``` to see what's inside or open-up **timber.php** to inspect for yourself

#### Grab your posts
```php
$context['posts'] = Timber::get_posts();
```
We're now going to grab the posts that are inside the loop and stick them inside our data object under the **posts** key. 

##### Timber::get_posts() usage

###### Use a [WP_Query](http://codex.wordpress.org/Class_Reference/WP_Query) array
```php
	$args = array(
		'post_type' => 'post',
		'tax_query' => array(
			'relation' => 'AND',
			array(
				'taxonomy' => 'movie_genre',
				'field' => 'slug',
				'terms' => array( 'action', 'comedy' )
			),
			array(
				'taxonomy' => 'actor',
				'field' => 'id',
				'terms' => array( 103, 115, 206 ),
				'operator' => 'NOT IN'
			)
		)
	);
	$context['posts'] = Timber::get_posts($args);
```

##### Use a [WP_Query](http://codex.wordpress.org/Class_Reference/WP_Query) string
```php
	$args = 'post_type=movies&numberposts=8&orderby=rand';
	$context['posts'] = Timber::get_posts($args);
```

##### Use Post ID numbers
```php
	$ids = array(14, 123, 234, 421, 811, 6);
	$context['posts'] = Timber::get_posts($ids);
```

#### Render

```php
Timber::render('index.twig', $context);
```
We're now telling Twig to grab **index.twig** and send it our data object. 