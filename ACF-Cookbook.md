Timber is designed to play nicely with (the amazing [Advanced Custom Fields](http://www.advancedcustomfields.com/)). It's not a requirement of course. But it's sorta like, come on! ya know?

### Image field type:
You can use the resulting images from an image field in your Twig templates. When setting up your custom fields you'll want to save the `image_id` to the field. The image object, url, etc. _will_ work but it's not as fool-proof.

##### The quick way (for most situations)

```
<img src="{{post.get_image('hero_image').src}}" />
```

##### The long way (for some special situations)

This is where we'll start in PHP.

```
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

```
<img src="{{post.hero_image.src|resize(500, 300)}}" />
```

* * * 

### Repeater field

In order to grab a repeater field, you'll need to run it through PHP (for now).

```
/* single.php */
$post = new TimberPost();
$post->my_repeater = get_field('my_repeater', $post->ID);
$data = Timber::get_context();
$data['post'] = $post;
Timber::render('single.twig', $data);
```

And then you can use it in a loop:

```
{# single.twig #}
<h2>{{post.title}}</h2>
<div class="my-list">
	{% for item in post.my_repeater %}
		<div class="item">
			<h4>{{item.name}}</h4>
			<h4>{{item.info}}</h4>
		</div>
	{% endfor %}
</div>
```