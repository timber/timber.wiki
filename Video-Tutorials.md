I'm in the midst of an install and walk-through on Timber, here are the screncasts thus far:

### Installing Timber
http://www.youtube.com/watch?v=_y3VFE1JogQ
![Installing Timber](http://i.ytimg.com/vi/_y3VFE1JogQ/maxresdefault.jpg)
In which we install Timber from GitHub, here's the relevant code:

```
$ cd /my-wordpress-install/wp-content/plugins/
$ git clone --recursive git@github.com:jarednova/timber.git
```

Now just activate in your WordPress admin screen

### Including a Twig template and sending data
![First timber lesson](http://i.ytimg.com/vi/SlMonnwVi5M/maxresdefault.jpg)

In which we use an existing WordPress template and implement a very simple Timber usage.

Here's the relevant code:

```php
/* index.php */
$context = array();
$context['headline'] = 'Welcome to my new Timber Blog!';
Timber::render('welcome.twig', $context);
```

```html
{# welcome.twig #}
<section class="welcome-block">
	<div class="inner">
		<h3>{{headline}}</h3>
		<p>This will be a superb blog, I will inform you every day</p>
	</div>
</section>
```