At Upstatement we've built Timber, a tool for creating sustainable WordPress themes. Unlike lots of frameworks, Timber lets you use pieces of it in your existing themes. 

<h3>The Problem</h3>
Over the last several years, we've written at least a dozen different WordPress themes. Each time, we set out to do it "right" this time. Oh it will be glorious! We'll have neatly organziaed functions. Our designers can make clean includes that we can use all over the place! Oh, and the code shall be crystal-clear; any developer who comes along later can surely build on-top of it. The wonderful future awaits.

But by the end, when design ambitions meet PHP meet real deadlines, we end up with files full of spaghetti code. The closing weeks turn into heartache when a missing '?>' will crash the entire site, or the client decides the homepage rail should be populated by a curated list instead of the most popular posts.

Well, that's how it used to be.

Over the last six months we've created a new way of building WodPress themes. Timber solves the theme building heartache in a few key ways:

<h4>Twig Template Language</h4>
Twig makes writing HTML with your WordPress variables a breeze. You don't have to constantly open and close PHP tags which reduces errors and debugging. Front-end designers love the simple syntax that lets them focus on tags and classes instead of PHP.

<h4>Organized Object-Oriented Methods</h4>
Need to get a thumbnail for the current post? No problem, with WordPress you can do something like this:

<pre class="brush: php; ">
	$url = wp_get_attachment_url( get_post_thumbnail_id($post->ID) );
	<img src="<?php echo $url; ?>" alt="Thumbnail for <?php echo $post->post_title; ?>" />
</pre>

But using Timber's simple methods you can use:

<pre class="brush: twig; ">
	<img src="{{post.get_thumbnail.get_url}}" alt="Thumbnail for {{post.post_title}}" />
</pre>

Which do you prefer? 

We've created objects for all the WordPress components you commonly use: Posts, Terms, Users, Images, Menus and Comments. For example, let's say you wanted to get all the terms on a post?

<pre class="brush: php; ">
$taxonomies = get_taxonomies('','names'); 
$terms = array();
foreach ($taxonomies as $taxonomy ) {
	$tax_terms = wp_get_post_terms( $post_id, $taxonomy, $args );
	$terms = array_merge($terms, $tax_terms);
}
echo '<ul class="term-list">';
foreach($terms as $term){
	echo '<li><a href="'.get_term_link( $term->ID, $term->taxonomy ).'">'.$term->name.'</a></li>'
}
echo '</ul>';
</pre>

Boom!

Okay, let's try the timber way:

<pre class="brush: twig; ">
<ul class="term-list">
{% for term in post.get_terms %}
	<li><a href="{{term.get_path}}">{{term.name}}</a></li>
{% endfor %}
</ul>
</pre>

<h3>Use a little, or use a lot</h3>
The tools I've come to rely on are the tools that evolve into your workflow. I didn't know I wanted to use jQuery or SASS until I started using them. Bit-by-bit they replaced the 'old' ways of doing things until I couldn't imagine life without them.

Timber lets you start with just a bit. Say you want to just include an html snippet with a variable from your database:

<pre class="brush: php; ">
/* home.php */
$data['welcome_message'] = get_option('welcome_message');
Timber::render('welcome.twig', $data);
</pre>

<pre class="brush: twig; ">
{# welcome.twig #}
<p class="intro">{{welcome_message}}</p>
</pre>


