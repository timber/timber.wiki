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
