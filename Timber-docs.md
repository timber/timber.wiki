## Timber

### Timber::get_context();
This is going to return an object with a lot of the common things we need across the site. Things like your nav, wp_head and wp_footer you'll want to start with each time (even if you over-write them later). You can do a ```print_r($context);``` to see what's inside or open-up **timber.php** to inspect for yourself.

#### Usage:
```php
$context = Timber::get_context();
$context['foo'] = 'bar';
Timber::render('single.twig', $context);
```

### Timber::get_posts($query = false, $class = 'TimberPost');
This is going to be your most-used method. It provides a myriad ways to get posts to use in your php files, you can...

#### Grab posts from the_loop
By not sending any arguments, get_posts will look in the current loop
```php
# home.php #
$context['posts'] = Timber::get_posts();
Timber::render('home.twig', $context);
```

#### Use a [WP_Query](http://codex.wordpress.org/Class_Reference/WP_Query) Array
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

#### Use a [WP_Query](http://codex.wordpress.org/Class_Reference/WP_Query) String
```php
	$args = 'post_type=movies&numberposts=8&orderby=rand';
	$context['posts'] = Timber::get_posts($args);
```

#### Use Post ID numbers
```php
	$ids = array(14, 123, 234, 421, 811, 6);
	$context['posts'] = Timber::get_posts($ids);
```

#### Using the proper class
What to do with the $class argument? This is what class the returned posts will be. By default it is a TimberPost, but you can also...

##### Make a subclass of TimberPost
Say you're doing an events site, you might add this to your theme:

```php
	class MyEvent extends TimberPost {

	function is_upcoming(){
		if ($this->event_date > time()){
			return true;
		}
		return false;
	}
```

Now in your archive-events.php file you might do this to get the results of the WordPress Loop Query returned to you as MyEvents:

```php

	$context = Timber::get_context();
	$context['events'] = get_posts(false, 'MyEvent');
	Timber::render('archive-events.twig', $context);
```

### Timber::render($file, $context = array(), $echo = true);
This is going to send your `$context` object to a twig file inside your `views/` directory.

```php
	Timber::render('index.twig', $context);
```
We're now telling Twig to grab **index.twig** and send it our data object. 

### Timber::get_sidebar($sidebar_file = 'sidebar.php');

#### You want a sidebar?

##### Method 1: PHP file
Let's say you've got the same contents going into your sidebar across the site you would
* Create a `sidebar.php` file in your theme directory (so `wp-content/themes/mytheme/sidebar.php`)

```php
# sidebar.php #
$context = array();
$context['widget'] = my_function_to_get_widget();
$context['ad'] = my_function_to_get_an_ad();
Timber::render('sidebar.twig', $context);
```

* Use that php file in your main php file (home.php, single.php, archive.php, etc):

```php
# single.php #
$context = Timber::get_context();
$context['sidebar'] = Timber::get_sidebar('sidebar.php');
Timber::render('single.twig', $context);
```

* In the final twig file make sure you have spot for your sidebar

```html
# single.twig #
<aside class="sidebar">
	{{sidebar}}
</aside>
```

##### Method 2: Twig file
In this example, you would populate your sidebar from your main PHP file (home.php, single.php, archive.php, etc).

* Make a Twig file for what your sidebar should be...

```html
# views/sidebar-related.twig #
<h3>Related Stories</h3>
{% for post in related %}
	<h4><a href="{{post.get_path}}">{{post.post_title}}</a></h4>
{% endfor %}
```

* Send data to it via your main PHP file

```php
# single.php #
$context = Timber::get_context();
$post = new TimberPost();
$post_cat = $post->get_terms('category');
$post_cat = $post_cat[0]->ID;
$context['post'] = $post;

$sidebar_context = array();
$sidebar_context['related'] = Timber::get_posts('cat='.$post_cat);
$context['sidebar'] = Timber::get_sidebar('sidebar-related.twig', $sidebar_context);
Timber::render('single.twig', $context);
```
* In the final twig file make sure you have spot for your sidebar

```html
# single.twig #
<aside class="sidebar">
	{{sidebar}}
</aside>
```