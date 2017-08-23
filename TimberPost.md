⚠️⚠️⚠️

**This page is deprecated! Check out the the [Timber\Post](https://timber.github.io/docs/reference/timber-post/) reference in the official documentation.**

⚠️⚠️⚠️

- [Overview](TimberPost#overview)
- [Initialize](TimberPost#initialize)
- [Properties](TimberPost#properties)
- [Methods](TimberPost#methods)

### Overview
This is used throughout Timber to represent posts retrieved from WordPress, making them available to Twig templates. When working with Timber, posts might be represented like this.

##### `single.php`

```php
$context = Timber::get_context();
$context['post'] = new TimberPost(); // It's a new TimberPost object, but an existing post from WordPress.
Timber::render('single.twig', $context);
```

##### `single.twig`

```twig
<article>
	<h1 class="headline">{{post.post_title}}</h1>
	<div class="body">
		{{post.content}}
	</div>
</article>
```

### Initialize
#### `new TimberPost();`
Create a new object to work with an existing WordPress post. When **inside the loop** you can safely use no arguments. Timber will figure out what post you're talking about based on the magic of WordPress

#### `new TimberPost(6219);`
This will generate a new TimberPost based on a post with ID #6219. You can safely use this in or out of the loop.

### Properties

It comes with all the fields you would expect from the WordPress database, all of which can be retrieved in a twig template with {{post.whatever}}

```
ID				// ID of the post
post_author    		// ID of the post author
modified_author         // ID of the post author who modified it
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
post_modified_gmt 	// timestamp in gmt time
post_parent    		// id of the parent post.
guid           		// global unique id of the post
menu_order     		// menu order
post_type      		// type of post: post, page, attachment, or custom string
post_mime_type 		// mime type for attachment posts
comment_count  		// number of comments
terms                   // taxonomy terms
{{custom_field}}	// whatever custom field you've added (in the post_meta table)
```

You notice that last one? Because Timber loves you, it also adds any custom fields in finds in the post meta table. So if I'm making a Cooking blog and I have `prep_time` set as a custom field, I can retrieve it in my template like so:

##### `single.twig`
```twig
<h1 class="headline">{{post.post_title}}</h1>
<h4 class="prep-time">Prep time: {{post.prep_time}}</h4>
```

Yum!

## Methods

#### Introduction
This is where the fun starts. You notice in this example from earlier:

##### `single.twig`
```twig
<article>
	<h1 class="headline">{{post.post_title}}</h1>
	<div class="body">
		{{post.content}}
	</div>
</article>
```

... when it came to the body of the post, I didn't use `{{post.post_content}}`. Why? The properties allow you access data **exactly as WordPress stores it**. So why not? Because you're probably used to a post's content coming over with `<p>` tags automatically added, shortcodes processed, etc. (via `the_content()` in php). To make this happen we need WordPress to run a method to actually make all of those things HTML-friendly. Thus, we use `{{post.content}}` to trigger this process.

Here's the list of the (built-in) methods you can run on a TimberPost

### Definitions

- [author](TimberPost#author)
- [children](TimberPost#children)
- [comments](TimberPost#comments)
- [content](TimberPost#content)
- [display_date](TimberPost#display_date)
- [edit_link](TimberPost#edit_link)
- [get_field](TimberPost#get_field)
- [has_term](TimberPost#has_term)
- [link](TimberPost#link)
- [next](TimberPost#next)
- [path](TimberPost#path)
- [permalink](TimberPost#permalink)
- [parent](TimberPost#parent)
- [prev](TimberPost#prev)
- [get_preview](TimberPost#get_preview)
- [tags](TimberPost#tags)
- [terms](TimberPost#terms)
- [title](TimberPost#title)
- [thumbnail](TimberPost#thumbnail)

- [can_edit](TimberPost#can_edit)

For the ease of definition, I'm assuming that the variable you're using in your Twig template is `post`. You don't have to of course, but I've found it's simple, clear (and easy to type).

#### author
###### `author()`
Gets you info on the author of the post

###### Usage:
```twig
	<h1>{{post.title}}</h1>
	<p class="byline">
		<a href="{{post.author.link}}">{{post.author.name}}</a>
	</p>
```

###### Returns:
[TimberUser](TimberUser) object


* * *

#### children
###### `children($post_type = 'any', $ChildPostClass = 'TimberPost');`
Returns an array of children on the post as TimberPosts (or other claass as you define).

###### Usage:
```twig
<h1>{{post.title}}</h1>
<h4>Inside this section:</h4>
<ul>
	{% for child in post.children %}
		<li><a href="{{child.link}}">{{child.title}}</a></li>
	{% endfor %}
</ul>
```

###### Arguments:

`$post_type = 'any'`
You might want to restrict to certain types of children in case other stuff gets all mucked in there. You can use 'parent' to use the parent's post type

`$childPostClass = 'TimberPost``
What class to use when returning child post objects. As you become a Timber pro, you might find yourself extending TimberPost for your site or app (optional)

###### Returns
**Array** of TimberPost objects

* * *

#### comments
###### `comments($ct = 0, $type = 'comment', $status = 'approve', $CommentClass = 'TimberComment')`
Gets the comments on a TimberPost and returns them as an array of TimberComments (or whatever comment class you set).

###### Usage:
A `single.twig` where I want to display the comments that people have left me:

```twig
	<h4>Comments:</h4>
	{% for comment in post.comments %}
		<div class="comment-{{comment.ID}} comment-order-{{loop.index}}">
			<p>{{comment.author.name}} said:</p>
			<p>{{comment.content}}</p>
		</div>
	{% endfor %}
```

There's some cool stuff going on here. You might want to read Twig's documentation on [for loops](http://twig.sensiolabs.org/doc/tags/for.html#for).

###### Arguments:

`$ct = 0`
Set the number of comments you want to get. `0` is analogous to "all"

`type = 'comment'`
For when other plugins use the comments table for their own special purposes, might be set to 'liveblog' or other depending on what's stored in yr comments table

`status = 'approve'`
Could be 'pending', etc.

`$CommentClass = 'TimberComment'`
What class to use when returning Comment objects. As you become a Timber pro, you might find yourself extending TimberComment for your site or app (obviously, totally optional)

###### Returns
**Array** of [TimberComment](TimberComment) objects

* * *

#### comment_count
#####

* * *

#### content
###### `content($page = 0)`
The grand-daddy of them all. This guy will return your posts content with WordPress filters run on it (like for shortcodes and wpautop).

###### Usage:
A `single.twig` where I want to display all text from the first page of content:

```twig
	<h1>{{post.title}}</h1>
	<div>{{post.content(1)}}</div>
```

###### Arguments:

`$page = 0`
For paginated content (anywhere you have `<!--nextpage-->` tags), this allows you to fetch a certain page (note: this is 1-based). `0` is analogus to 'all', where `1` will return the first page, `2` will return just the second page, etc.

***

#### display_date
Instead of the method below, use this code to display the date in the format set in the WordPress admin:

```twig
<h1 class="headline">{{post.title}}</h1>
<p class="dateline">Posted on {{post.post_date|date}}</p>
```

Using this filter, you can use any of the "date" properties that are stored with your post. For example...

```twig
<h1 class="headline">{{post.title}}</h1>
<p class="dateline">Last updated: {{post.post_date_modified|date}}</p>
```


##### display_date (deprecated)

###### `display_date($use = 'post_date')`

Here we take whatever date formatting you've set in the WordPress admin and apply it to the post_date.

###### Usage:
```twig
<h1 class="headline">{{post.title}}</h1>
<p class="dateline">Posted on {{post.display_date}}</p>
```

###### Arguments:
`$use = 'post_date'`
What field do you want to use? 99% of the time, it's probably just post_date, but maybe you need post_date_gmt, post_modified or post_modified_gmt -- and who am I to judge?

###### Returns
**String** (of the date) -- something like "June 20, 2013"

* * *

#### get_field

###### `get_field($field_name)`

Return a custom field, triggering filters/processing/actions on that specific field. Other plugins like Advanced Custom Fields, Pods, etc. can use this to send data that's more robust than what is simply stored in the field in the `post_meta` table.

###### Usage:
```twig
<h1>My favorite movies:</h1>
<ol>
{% for movie in post.get_field('my_movie_repeater') %}
	<li><a href="{{movie.imdb_link}}">{{movie.title}}</a></li>
{% endfor %}
</ol>
```

###### Arguments:
`$field` (string, required)
The field name to retrive and process.

###### Returns
Mixed

* * *

#### has_term

###### `has_term($term_name_or_id, $taxonomy = 'all')`

Test for whether a post has a particular term on it or not. By default it tests against all taxonomies, but the user can look at a specific taxonomy

###### Usage:
```twig
<h1>{{post.title}}</h1>
{% if post.has_term('gallery') %}
	<p>Photo gallery by {{post.author.name}}</p>
{% else %}
	<p>Article by {{post.author.name}}</p>
{% endif %}
```

###### Arguments:
`$term_name_or_id` (string or int, required)

* * *

#### link

###### `link`

###### Usage
```twig
<h2><a href="{{post.link}}">{{post.title}}</a></h2>
```

###### Returns
**String** permalink to the post (so something like `http://mywebsite.com/13/06/my-blog-post`).

* * *

#### next

###### `next($by_taxonomy = false)`

###### Usage
```twig
<h4>Next Entry:</h4>
<h3>{{post.next.title}}</h3>
<p>{{post.next.get_preview(25)}}</p>
```

... you can also retrieve the next post from that same category.

```twig
<h4>Next Entry:</h4>
<h3>{{post.next('category').title}}</h3>
<p>{{post.next('category').get_preview(25)}}</p>
```

In the future, other taxonomies should be supported but for now we're relying on WordPress's `get_adjacent_post` function which only accepts category as the taxonomy.

* * *

#### parent
###### `parent`

###### Returns
**TimberPost** the post object of the post's parent.
**False** if the post doesn't have a parent

* * *

#### permalink
###### `permalink`

###### Returns
**String** the permalink of the post in question -- whatever WordPress has in its database.

* * *

#### path
###### `path`

###### Returns
**String** the **relative** path of the post in question.

* * *

#### prev

###### `prev($by_taxonomy = false)`

###### Usage
```twig
<h4>Prior Entry:</h4>
<h3>{{post.prev.title}}</h3>
<p>{{post.prev.get_preview(25)}}</p>
```

... you can also retrieve the prior post from that same category.

```twig
<h4>Prior Entry:</h4>
<h3>{{post.prev('category').title}}</h3>
<p>{{post.prev('category').get_preview(25)}}</p>
```

In the future, other taxonomies should be supported but for now we're relying on WordPress's `get_adjacent_post` function which only accepts category as the taxonomy.

* * *

#### get_preview

###### `get_preview($len = 50, $force = false, $readmore = 'Read More', $strip = true, $end = "&hellip;")`

This is a method you'll fall in love with for smartly displaying a preview of your post in a tease.

###### Usage:
```twig
<h2>{{post.title}}</h2>
<div class="tease-text">{{post.get_preview(40)}}</div>
```

###### Arguments
`$len = 50` The number of words that WP should use to make the tease. (Isn't this better than [this mess](http://wordpress.org/support/topic/changing-the-default-length-of-the_excerpt-1?replies=14)?). If you've set a post_excerpt on a post, we'll use that for the preview text; otherwise the first X words of the post_content

`$force = false` What happens if your custom post excerpt is longer then the length requested? By default (`$force = false`) it will use the full `post_excerpt`. However, you can set this to true to *force* your excerpt to be of the desired length

`$readmore = 'Read More'` The text you want to use on the 'readmore' link

`$strip = true` Strip tags? yes or no. tell me!

`$end = "&hellip;"` The fragment you want to append to the text if it needed to be trim. By default, Timber uses the [ellipsis character](https://en.wikipedia.org/wiki/Ellipsis).

###### Returns
**String** (of the post preview)

* * *

#### terms()
###### `terms($tax = 'any', $merge = true)`

###### Usage:
```twig
<h2>{{post.post_title}}</h2>
<div class="tags">Tagged with:
	<ul class="tag-list">
	{% for term in post.terms('tags') %}
		<li><a href="{{term.link}}">{{term.name}}</a></li>
	{% endfor %}
	</ul>
</div>
```

###### Arguments

`$tax = 'any'` What taxonomy to pull from, defaults to all of them. You can use custom ones, or built-in WordPress taxonomies (category, tag). Timber plays nice and figures out that tag/tags/post_tag are all the same (and categories/category), for custom taxonomies you're on your own.

`$merge = true` Should the resulting array be one big one (true)? Or should it be an array of sub-arrays for each taxonomy (false)?

###### Returns:
**Array** of [TimberTerms](TimberTerm) for you to use as you will.

* * *

#### thumbnail

###### `thumbnail()`

This will return an image object of the thumbnail/featured image attached to a post

###### Usage:
```twig
<h2>{{post.title}}</h2>
<img src="{{post.thumbnail.src}}" class="post-thumb"/>
```

###### Returns
**[[TimberImage]]** of your thumbnail

* * *

#### title

###### `title()`

This returns the title of the post after WP's filters have run. This is analogous to `the_title()` in standard WP template tags. 

###### Usage:
```twig
<h1 class="main-headline">{{post.title}}</h1>
```

* * *

#### can_edit
###### `can_edit()`
Can the current user edit the post in question? let's find out.

###### Usage:
```twig
<h2>{{post.post_title}}</h2>
<p>{{post.get_preview(25)}}</p>
{% if post.can_edit %}
	<a href="{{post.get_edit_url}}">Edit me!</a>
{% endif %}
```

###### Returns:
**Boolean** true (user can edit) or false.

#### edit_link
###### `edit_link()`
Gets the URL that will link an editor or admin to the WordPress backend to edit the post.

###### Usage:
```twig
<h2>{{post.title}}</h2>
<p>{{post.get_preview(25)}}</p>
{% if post.can_edit %}
	<a href="{{post.edit_link}}">Edit me!</a>
{% endif %}
```

###### Returns:
**String** of the URL (if the user can edit), false otherwise.