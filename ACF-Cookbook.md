Timber is designed to play nicely with (the amazing) [Advanced Custom Fields](http://www.advancedcustomfields.com/). It's not a requirement, of course.

While data saved by ACF is available via `{{post.my_acf_field}}` you will often need to do some additional work to get back the _kind_ of data you want. For example, images are stored as image ID#s which you might want to translate into a specific image object. Read on to learn more about those specific exceptions.

### WYSIWYG field (and other requiring text):
```html+django
<h3>{{post.title}}</h3>
<div class="intro-text">
     {{post.get_field('my_wysiwyg_field')}}
</div>
```

This will apply your expected paragraph breaks and other pre-processing to the text.

### Image field type:
You can retrieve an image from a custom field, then use it in a Twig template. The most reliable approach is this: When setting up your custom fields you'll want to save the `image_id` to the field. The image object, url, etc. _will_ work but it's not as fool-proof.

##### The quick way (for most situations)

```html+django
<img src="{{TimberImage(post.get_field('hero_image')).src}}" />
```

##### The long way (for some special situations)

This is where we'll start in PHP.

```php
/* single.php */
$post = new TimberPost();
if (isset($post->hero_image) && strlen($post->hero_image)){
	$post->hero_image = new TimberImage($post->hero_image);
}
$data = Timber::get_context();
$data['post'] = $post;
Timber::render('single.twig', $data);
```

`TimberImage` should be initialized using a WordPress image ID#. It can also take URLs and image objects, but that requires extra processing.

You can now use all the above functions to transform your custom images in the same way, the format will be:

```html+django
<img src="{{post.hero_image.src|resize(500, 300)}}" />
```

* * * 

### Repeater field

You can access repeater fields right in twig files now:
```html+django
{# single.twig #}
<h2>{{post.title}}</h2>
<div class="my-list">
	{% for item in post.get_field('my_repeater') %}
		<div class="item">
			<h4>{{item.name}}</h4>
			<h6>{{item.info}}</h6>
			<img src="{{TimberImage(item.picture).src}}" />    
		</div>
	{% endfor %}
</div>
```

* * * 

### Getting ACF info:
You can grab specific field label data like so:

```php
/* single.php */
$context["acf"] = get_field_objects($data["post"]->ID);
```

```html+django
{{ acf.your_field_name_here.label }}
```