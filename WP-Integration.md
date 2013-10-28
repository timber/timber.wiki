Timber plays nice with your existing WordPress setup. You can still use other plugins, etc. Here's a rundown of the key points:

### Scripts + Stylesheets
What happened to `wp_head()` and `wp_footer()`? Don't worry, they haven't gone away. In fact, they have a home now in the `Timber::get_context()` object. When you setup your PHP file, you should do something like this:

```
/* single.php */
$data = Timber::get_context();
$data['post'] = new TimberPost();
Timber::render('single.twig', $data);
```

Now in the corresponding Twig file:

```
{# single.twig #}
<html>
	<head>
	<!-- Add whatever you need in the head, and then...-->
	{{wp_head}}
	</head>

	<!-- etc... -->

	<footer>
		Copyright &copy; {{"now"|date('Y')}}
	</footer>
	{{wp_footer}}
	</body>
</html>
```

WordPress will inject whatever output had been loaded into `wp_head()` and `wp_footer()` through these variables.

* * *

### Functions
But my theme/plugin has some functions I need! Do I really have to re-write all of them?

No.

Let's say you modified twentyeleven and need some of the functions back. Here's the quick-and-dirty way:

```
<div class="posted-on">{{function("twentyeleven_posted_on")}}</div>
```

Oh. That's not so bad. What if there are arguments? Easy:

```
{# single.twig #}
<div class="admin-tools">
	{{function('edit_post_link', 'Edit', '<span class="edit-link">', '</span>')}}
</div>
```

Nice! Any gotchas? Unfortunately yes. While the above example will totally work in a single.twig file it will not in a loop. Why? Single.twig/single.php retain the context of the current post. Thus for a function like `edit_post_link` (which will try to guess the ID# of the post you want to edit, based on the current post in the loop), the same function requires some modification in a file like `archive.twig` or `index.twig`. There, you will need to explicitly set the post ID:

```
{# index.twig #}
<div class="admin-tools">
	{{function('edit_post_link', 'Edit', '<span class="edit-link">', '</span>', post.ID)}}
</div>
```

You can also use `fn('my_function')` as an alias.

### Actions

```
{% do action('my_action') %}
{% do action('my_action',param1,param2,...) %}
```
The `do` tag works just like `{{` but it will prevent any output.

### Filters

```
{{ post.content|apply_filters('my_filter') }}
{{ "my custom string"|apply_filters('my_filter',param1,param2,...) }}
```

* * *

### Widgets! Everyone loves widgets!

Of course they do...

```
$data['footer_widgets'] = Timber::get_widgets('footer_widgets');
```

...where 'footer_widgets' is the registered name of the widgets you want to get(in twentythirteen these are called `sidebar-1` and `sidebar-2` )

Then use it in your template:

```
{# base.twig #}
<footer>
	{{footer_widgets}}
</footer>
```


