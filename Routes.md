Timber implements Express-style Routing to make it easy for you to do custom pagination and anything else you might dream up. OMG so easy!

#### Some examples
```php
/* functions.php */
/* this can be called anywhere, don't hook it to init or other actions or it might be called to late */	
		Timber::add_route('info/:name', function($params){
			$query = 'posts_per_page=3&post_type='.$params['name'];
			Timber::load_template('archive.php', $query);
		});

		Timber::add_route('info/:name/page/:pg', function($params){
			$query = 'posts_per_page=3&post_type='.$params['name'].'&paged='.$params['pg'];
			Timber::load_template('archive.php', $query);
		});
	
```

#### add_route
###### `add_route($pattern, $callback)`

###### Usage:
A `functions.php` where I want to display custom paginated content:

```php
	Timber::add_route('info/:name/page/:pg', function($params){
		//make a custom query based on incoming path and run it...
		$query = 'posts_per_page=3&post_type='.$params['name'].'&paged='.intval($params['pg']);
		query_posts($query);

		//load up a template which will use that query
		Timber::load_template('archive.php');
	});
```

###### Arguments:

`$pattern` (required)
Set a pattern for Timber to match on, by default everything is handled as a string. Any segment that begins with a `:` is handled as a variable, for example:

**To paginate:**
```
page/:pagenum
```

**To edit a user:**
```
my-users/:userid/edit
```

`$callback`
A function that should fire when the pattern matches the request. Callback takes one argument which is an array of the parameters passed in the URL.

* * *