### Other Getting Started Articles
1. [Setup](Getting-Started%3A-Setup)
2. This one.


## Your first Timber project
### Let's start with your single post
Find this file: (btw if you have no idea what I'm talking about you should go to the [setup article](Getting-Started%3A-Setup)
```html
	wp-content/themes/{timber-starter-theme}/views/single.twig
```

Brilliant! Open it up.

```html
{% extends "base.twig" %}
{% block content %}
	<div class="content-wrapper">
		<article class="post-type-{{post.post_type}}" id="post-{{post.ID}}">
			<section class="article-content">
				<h1 class="article-h1">{{post.title}}</h1>
				<h2 class="article-h2">{{post.subtitle}}</h2>
				<p class="blog-author"><span>By</span> {{ post.author.name }} <span>&bull;</span> {{ post.display_date }}</p>
				{{post.content}}
			</section>
		</article>
	</div> <!-- /content-wrapper -->
{% endblock %}
```

#### This is the fun part.

```html
<h1 class="article-h1">{{post.title}}</h1>
```

This is now how we now call stuff from the WordPress API. Instead of this familiar face:

```html
<h1 class="article-h1"><?php the_title(); ?></h1>
```
This is how WordPress wants you to interact with its API. Which sucks. Because soon you get things like:

```html
<h1 class="article-h1"><a href="<?php get_permalink(); ?>"><?php the_title(); ?></a></h1>
```
Okay, not _too_ terrible, but doesn't this (Timber) way look so much nicer:
```html
<h1 class="article-h1"><a href="{{post.permalink}}">{{post.title}}</a></h1>
```

It gets better. Let's explain some other concepts.
```html
{% extends "base.twig" %}
```

This means that `single.twig` is using `base.twig` as its parent template. That's why you don't see any `<head>`, `<header>`, or `<footer>` tags, those site-wide (usually) things are all controlled in `base.twig`.

What if you want modify

If they're not? No prob, you can make single extend `base-single.twig` or just include _all_ the markup inside of `single.twig`.

```html
{% block content %} / {% endblock %}
```
If you were to peak into **base.twig** you would see a matching set of `{% block content %} / {% endblock %}` tags. **single.twig** is replacing the content of base's `{% block content %}` with its own.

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
