OMG so easy!

```php
/* functions.php */
function add_routes(){
Timber::add_route('info/:name', function($params){
				$query = 'posts_per_page=3&post_type='.$params['name'];
				query_posts($query);
				Timber::load_template('archive.php');
			});

			Timber::add_route('info/:name/page/:pg', function($params){
				$query = 'posts_per_page=3&post_type='.$params['name'].'&paged='.$params['pg'];
				query_posts($query);
				Timber::load_template('archive.php');
			});
		}