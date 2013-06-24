At Upstatement we've built Timber, a tool for creating sustainable WordPress themes. Unlike lots of frameworks, Timber is a plugin that lets you use the pieces you need in your theme. 

<a class="btn-large" href="http://github.com/jarednova/timber">View on GitHub</a>

<h3>WordPress is awesome, but the_loop isn't</h3>
Timber helps you create fully-customized WordPress themes faster with more maintainable code. With Timber, you write your HTML using the <a href="http://twig.sensiolabs.org/">Twig Template Engine</a>  separate from your PHP files. 

This cleans-up your theme code so your php file is responsible just for the data, while your twig/html file can focus 100% on HTML and display.

Once Timber is installed and activated in your plugin directory, any WordPress theme can take advantage of the power of Twig and other Timber features.

<h4>The Problem</h4>
Over the last several years, we've written dozens of WordPress themes for our clients. Each time, we set out to do it "right" this time. Oh it will be glorious! We'll have neatly organized functions. Our designers can make clean includes that we can use all over the place! Oh, and the code shall be crystal-clear; any developer who comes along later can surely build on-top of it. The joyous future awaits.

But by the end, when design ambitions meet PHP meet real deadlines, we end up with files full of spaghetti code. The closing weeks turn into heartache when a missing '?>' crashes the entire site, or the client decides the sidebar should be populated by a curated list instead of the most popular posts.

Well, that's how it used to be.

Over the last six months we've created a new way of building WordPress themes. We've made more sites with more features and less bugs. Timber solves the theme building heartache in a few key ways:
<ul>
<li><strong>Less Mess:</strong> Timber cleans up your PHP/HTML with <a href="#twig">Twig</a>, an awesome PHP template language.</li>
</li>
<li><strong>Less Stress: </strong>Reduce the weight of your code by using Timber's <a href="#methods">object-oriented interface</a> to WordPress's various functions. 
</li>
<li><strong>Works at your pace: </strong> A lot of very promising WP frameworks ask you to work entirely in their system ("step 1: throw everything out"). With Timber, you can <a href="#integrate">integrate the pieces you need with existing themes</a>; no need to start from scratch.
</li>
</ul>

<h3 id="twig">Twig Template Language</h3>
Twig makes writing HTML with your WordPress variables a breeze. You don't have to constantly open and close PHP tags which reduces errors and debugging. Front-end designers love the simple syntax that lets them focus on tags and classes instead of PHP.

Here's a simple example in WordPress:
<pre class="brush: php;">
	<h1 class="article-h1"><a href="<?php get_permalink(); ?>"><?php the_title(); ?></a></h1>
</pre>

Here's the same thing, but with Timber:
<pre class="brush: twig;">
	<h1 class="article-h1"><a href="{{post.get_permalink}}">{{post.post_title}}</a></h1>
</pre>

That's just the beginning. Twig lets you take advantage of powerful features like <a href="http://twig.sensiolabs.org/doc/tags/for.html" target="_blank">loops</a> and <a href="http://twig.sensiolabs.org/doc/tags/extends.html">template inheritance</a> to clean-up and organize your HTML! (and reduce the amount of PHP you have to write in the first place).

<h3 id="methods">Organized Object-Oriented Methods</h3>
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

We've created objects for all the WordPress components you commonly use: Posts, Terms, Users, Images, Menus and Comments. For example, let's say you wanted to list all the terms on a post?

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

Ay-ay-ay! Okay, let's try the Timber way:

<pre class="brush: twig; ">
<ul class="term-list">
{% for term in post.get_terms %}
	<li><a href="{{term.get_path}}">{{term.name}}</a></li>
{% endfor %}
</ul>
</pre>

<h3 id="integrate">Use a little, or use a lot</h3>
The tools I've come to rely on are the tools that evolve into your workflow. I didn't know I wanted to use jQuery or SASS until I started using them. Bit-by-bit they replaced the 'old' ways of doing things until I couldn't imagine life without them.

Timber lets you start with just a bit. Say you want to just include an HTML snippet with a variable from your database:

<pre class="brush: php; ">
/* home.php */
$data['welcome_message'] = get_option('welcome_message');
Timber::render('welcome.twig', $data);
</pre>

<pre class="brush: twig; ">
{# welcome.twig #}
<p class="intro">{{welcome_message}}</p>
</pre>

Just that easy. On GitHub, you can watch a step-by-step screencast tutorial showing you how to integrate Timber into your existing theme.

<h4>Next steps</h4>
At Upstatement, we're using Timber in production for major clients. It's become as much of our technical process as jQuery, Git or SASS. But it's still a tool very much in-development. We'll continue to release updates, improvements and new components as we discover them. 

We're looking for other developers and designers who care about making theming easier to try, test and collaborate.

<a class="btn-large" href="http://github.com/jarednova/timber">View on GitHub</a>
<a class="btn-large" href="http://www.youtube.com/watch?v=_y3VFE1JogQ">Watch the Install Screencast</a>