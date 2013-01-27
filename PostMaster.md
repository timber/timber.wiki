## Functions

### loop_to_array($limit = 99999);
```php
$posts = PostMaster::loop_to_array();
```
```php
$posts = PostMaster::loop_to_array(5);
```
* **accepts**
 * $limit (int) a number to truncate your posts.
* **returns:** an array of post objects from your loop

### loop_to_post()
* **returns:** a post object from your loop.

### get_post_id_by_name($post_name);
* **returns:** an integer with the found post_name

### get_posts_info($query)
* **accepts** a WP_Query string or array to run, or an array of post ids
```php
example of string query
```
```php
example of array query
```
```php
$posts = PostMaster::get_posts_info(array(3, 34, 762, 6737));
```

### get_post_info($post_id);

### get_posts_by_meta($key, $value);

### get_post_by_meta($key, $value);
	
	
	


	

		
		
