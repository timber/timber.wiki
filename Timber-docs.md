# _[Here is a link](http://timber.github.io/timber/) to the new documentation. This wiki is out of date and no longer maintained._

## Timber
- [Overview](Timber-docs#overview)
- [Methods](Timber-docs#methods)

### Overview
This is the granddaddy of objects. It's going to supply the big stuff for the smaller stuff ([Timber Posts](TimberPost), [TimberImages](TimberImage), [TimberTerms](TimberTerm), etc.) to operate.

## Methods

### Definitions

- [get_context](Timber-docs#get_context)
- [get_posts](Timber-docs#get_posts)
- [get_post](Timber-docs#get_post)
- [get_sidebar](Timber-docs#get_sidebar)
- [render](Timber-docs#render)
- [render_string](Timber-docs#render_string)
- [compile](Timber-docs#compile)
- [compile_string](Timber-docs#compile_string)


#### get_context
###### `Timber::get_context();`
This is going to return an object with a lot of the common things we need across the site. Things like your nav, wp_head and wp_footer you'll want to start with each time (even if you over-write them later). You can do a ```$context = Timber::get_context(); print_r($context);``` to see what's inside or open-up **timber.php** to inspect for yourself.

###### Usage:
```php
$context = Timber::get_context();
$context['foo'] = 'bar';
/* for testing: */
//print_r($context);
Timber::render('single.twig', $context);
```

#### get_posts

###### `Timber::get_posts($query = false, $class = 'TimberPost');`
This is going to be your most-used method. It provides a myriad ways to get posts to use in your php files, you can...

###### Grab posts from the_loop
By not sending any arguments, get_posts will look in the current loop

Note: `get_posts` will honour the default `Blog pages show at most` setting in Reading Settings in the admin, otherwise you can override it as you usually do in `WP_Query`.
```php
/* home.php */
$context['posts'] = Timber::get_posts();
Timber::render('home.twig', $context);
```

###### Use a [WP_Query](http://codex.wordpress.org/Class_Reference/WP_Query) Array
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

###### Use a [WP_Query](http://codex.wordpress.org/Class_Reference/WP_Query) String
```php
	$args = 'post_type=movies&numberposts=8&orderby=rand';
	$context['posts'] = Timber::get_posts($args);
```

###### Use Post ID numbers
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

		function is_upcoming() {
			if ($this->event_date > time()) {
				return true;
			}
			return false;
		}
	}
```

Now in your archive-events.php file you might do this to get the results of the WordPress Loop Query returned to you as MyEvents:

```php

	$context = Timber::get_context();
	$context['events'] = Timber::get_posts(false, 'MyEvent');
	Timber::render('archive-events.twig', $context);
```

### `Timber::render($file, $context = array(), $echo = true);`
This is going to send your `$context` object to a twig file inside your `views/` directory.

```php
	Timber::render('index.twig', $context);
```
We're now telling Twig to grab **index.twig** and send it our data object. 

#### get_post
###### Timber::get_post($query, $PostClass = 'TimberPost');

Works the same as [get_posts](Timber-docs#get_posts) but limited to one post as the return object.

#### get_sidebar
###### `Timber::get_sidebar($sidebar_file = 'sidebar.php');`

###### Method 1: PHP file
Let's say you've got the same contents going into your sidebar across the site you would
* Create a `sidebar.php` file in your theme directory (so `wp-content/themes/mytheme/sidebar.php`)

```php
/* sidebar.php */
$context = array();
$context['widget'] = my_function_to_get_widget();
$context['ad'] = my_function_to_get_an_ad();
Timber::render('sidebar.twig', $context);
```

* Use that php file in your main php file (home.php, single.php, archive.php, etc):

```php
/* single.php */
$context = Timber::get_context();
$context['sidebar'] = Timber::get_sidebar('sidebar.php');
Timber::render('single.twig', $context);
```

* In the final twig file make sure you have spot for your sidebar

```html
{# single.twig #}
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

```twig
{# single.twig #}
<aside class="sidebar">
	{{sidebar}}
</aside>
```
* * *

#### render
###### Timber::render($twig_file, $data = null, $expires = false, $cache_mod = TimberLoader::CACHE_USE_DEFAULT);

###### Usage:
```php
	$context = Timber::get_context();
	Timber::render('home.twig', $context);
```

```php
	$context = Timber::get_context();
	$data = some_custom_fuction();
	$context['databoard'] = Timber::render('inc/dashboard.twig', $data, false);
```

###### Arguments
`$twig_file`
The file inside of your `views` directory (located in your theme) you want to send to. You can of course, send this to subfolders inside of views.

Just to be super-clear:
```
/wp-content/themes/mytheme/views/whatever.twig
```

`$data = null`
**Array** of data the Twig file can use. The child properties will be available at the top level. For example:
```php
$context = Timber::get_context();
$context['thing'] = 'My Thang';
Timber::render('test.twig', $context);
```

```twig
{# test.twig #}
{{thing}} <!-- will output "My Thang" -->
{{context}} <!-- will output nothing (throw silent error) -->
```

* * *

#### compile
###### Timber::compile($twig_file, $data = null, $expires = false, $cache_mod = TimberLoader::CACHE_USE_DEFAULT, $via_render = false);

same syntax as render(), but it returns the output instead of echoing it out

* * *
#### render_string
###### Timber::render_string($twig_snippet, $data);

Rather than making an external template file, you can send a snippet directly in PHP:
```php
Timber::render_string('<h1>{{my_title}}</h1>', array('my_title' => 'Hello World'));
```

* * *
#### compile_string
###### Timber::compile_string($twig_snippet, $data);

Similar to `Timber::render_string` but returns the result instead of echoing it. Rather than making an external template file, you can send a snippet directly in PHP:
```php
$compiled_version = Timber::compile_string('<h1>{{my_title}}</h1>', array('my_title' => 'Hello World'));
```
