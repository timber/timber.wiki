⚠️⚠️⚠️

**This page is deprecated! Check out the the [Timber\Term](https://timber.github.io/docs/reference/timber-term/) reference in the official documentation.**

⚠️⚠️⚠️

Here's some stuff Timber lets you do with Wordpress taxonomy terms.

### Getting Terms

Inside of your `.php` file, you can fetch terms with:

```php
	$context['categories'] = Timber::get_terms('category');
	Timber::render('index.twig', $context);
```

... where the first argument is the name of the taxonomy.

### Displaying Terms

Then inside your `.twig` file, you can loop through these just like an array of posts:

```html
<ul class="cat-list">
	{% for cat in categories %}
		<li><a href="{{cat.link}}">{{cat.name}}</a></li>
	{% endfor %}
</ul>
```

### Getting Terms (with arguments)

To add arguments using the properties available to WordPress core's [get_terms](http://codex.wordpress.org/Function_Reference/get_terms) function, send them as the 2nd argument. In this example we're going to display categories heiraricaly, so we only want the terms with '0' as the parent.

```php
	$context['categories'] = Timber::get_terms('category', array('parent' => 0));
	Timber::render('index.twig', $context);
```

##### Display:

```html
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

### Getting and Displaying single Term object inside *.twig
set the term object

`{% set term = TimberTerm(tax_id) %}`

getting the term data

`<a href="{{ term.link }}">{{ term.title }}</a>`

## Posts with Terms

### Displaying a term's associated posts
You often have to find the posts that have been tagged with a certain term (be it a category, tag or custom taxonomy). Timber makes it easy:

```html
<h2>Posts tagged with "{{term.name}}"</h2>
{% for post in term.get_posts %}
	<h3>{{post.title}}</h3>
{% endfor %}
```

You can send an argument string to `get_posts` in the same way you do to WP_Query (or `Timber::get_posts`) like so:
```html
{% for post in term.get_posts('numberposts=5') %}
```

Arrays are cool too, here's how Twig handles those:
```html
{% for post in term.get_posts({'numberposts' : 5, 'orderby' : 'title'}) %}
```


