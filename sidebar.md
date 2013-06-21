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