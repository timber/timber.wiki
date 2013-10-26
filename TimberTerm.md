Here's some stuff you can do with terms in Timber

### Getting Terms

Inside of your `.php` file, you can fetch terms with:

```
<?php
	$context['categories'] = Timber::get_terms('category');
	Timber::render('index.twig', $context);
```

... where the first argument is the name of the taxonomy.

### Displaying Terms

Then inside your `.twig` file, you can loop through these just like an array of posts:

```
<ul class="cat-list">
	{% for cat in categories %}
		<li><a href="{{cat.link}}">{{cat.name}}</a></li>
	{% endfor %}
</ul>
```

### Getting Terms (with arguments)

To add arguments using the properties available to WordPress core's [get_terms](http://codex.wordpress.org/Function_Reference/get_terms) function, send them as the 2nd argument. In this example we're going to display categories heiraricaly, so we only want the terms with '0' as the parent.

```
<?php
	$context['categories'] = Timber::get_terms('category', array('parent' => 0));
	Timber::render('index.twig', $context);
```

##### Display:

```
<ul class="cat-list">
{% for cat in categories %}
	<li><a href="{{cat.link}}">{{cat.name}}</a></li>
	{% if cat.children %}
	<ul class="cat-list-children">
		{% for child in cat.children %}
			<li><a href="{{child.link}}">{{child.name}}</a></li>
		{% endfor %}
	</ul>
	{% endif %}
{% endfor %}
</ul>
```

