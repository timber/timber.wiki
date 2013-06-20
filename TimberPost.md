- [Overview](TimberPost#overview)
- [Properties](TimberPost#properties)
- [Methods](TimberPost#methods)

### Overview
This is used throughout Timber to represent posts retrived from WordPress, when working with Timber, it might be represented with something like this:

##### `single.php`

```php
$context = Timber::get_context();
$context['post'] = new TimberPost();
Timber::render('single.twig', $context);
```

##### `single.twig`

```html
<article>
	<h1 class="headline">{{post.post_title}}</h1>
	<div class="body">
		{{post.get_content}}
	</div>
</article>
```

### Properties

It comes with all the fields you would expect from the WordPress database, all of which can be retrived in a twig template with {{post.whatever}}

```
ID					// ID of the post
post_author    		// ID of the post author
post_date      		// timestamp in local time
post_date_gmt  		// timestamp in gmt time
post_content   		// Full (unprocessed) body of the post
post_title     		// title of the post
post_excerpt   		// excerpt field of the post, caption if attachment
post_status    		// post status: publish, new, pending, draft, auto-draft, future, private, inherit, trash
comment_status 		// comment status: open, closed
ping_status    		// ping/trackback status
post_password  		// password of the post
post_name      		// post slug, string to use in the URL
post_modified  		// timestamp in local time
post_modified_gmt 	// timestatmp in gmt time
post_parent    		// id of the parent post. If attachment, id of the post that uses this image
guid           		// global unique id of the post
menu_order     		// menu order
post_type      		// type of post: post, page, attachment, or custom string
post_mime_type 		// mime type for attachment posts
comment_count  		// number of comments
{{custom_field}}	// whatever custom field you've added (in the post_meta table)
```

You notice that last one? Because Timber loves you it also adds any custom fields in finds in the post meta table. So if I'm making a Cooking blog and I have `prep_time` set as a custom field, I can retrive it in my template like so:

##### `single.twig`
```
<h1 class="headline">{{post.post_title}}</h1>
<h4 class="prep-time">Prep time: {{post.prep_time}}</h4>
```

Yum!

### Methods

#### Extending `Model`

You can extend a `Model` like you would any PHP class. When extending a model there are a few variables you might be interested in.

	class MyModel extends Model {
	    // Default model data used when a new model is created
	    public $defaults             = array();
	    // Attributes that are OK to send over the wire
	    public $json_fields          = array();
	    // Attributes that can be updated over the wire
	    public $editable_json_fields = array();
	}

### \mtv\models\Collection

A `Collection` represents a bunch of models. It has only a few functions but it acts as the gateway to retrieving models. You can treat a `Collection` object as an array.

**Constructor** `$collection = new Collection( [$attributes] )`

**add** `$collection->add( $model )`

**clear** `$collection->clear()`

**to_json** `$collection->to_json()`