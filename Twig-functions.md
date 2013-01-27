### render_twig($templates, $data, $display = true);
#### Accepts:
* $templates a string or array of templates to seek in your /views directory
* $display your array of data to send to the html file
* $display whether to output the rendered template or return it

#### Cookbook
```php
render_twig('single.html', $data);
```
This will send your data to the index.html file and render it to the page
```php
render_twig(array('single-portfolio.html', 'single.html'), $data);
```
This will look for a single-portfolio.html to render the page's contents; if it can't be found, it will fallback to single.html.
```php
$data['sidebar'] = render_twig('sidebar.html', $sidebar_data, false);
```
This is a good example of when you might want to have the sidebar rendered independently with its own batch of data. It's then returned to the data object so it can be sent to the final template for display. Here's a full example imagining a more complex use-case:
```php
$post = PostMaster::loop_to_post();
$data['post'] = $post;
$sidebar_data['events'] = PostMaster::get_posts_info('post_type=events');
$data['sidebar'] = render_twig(array('sidebar-'.$post->post_name.'.html','sidebar.html'), $sidebar_data, false);
render_twig(array('single-portfolio.html', 'single.html'), $data);
```
