[[Description]]

WordPress templating is broken. I say this not as a WordPress hater -- but as a lover of (almost) everything. It's simple, it's flexible and you don't have to be an advanced user to make something really powerful and advanced.

The admin gives writers and editors a clean and sensibly organized interface to focus on their writing and content. The conventions provide (which could use improvement) developers a sensible framework to make really powerful plugins (for the counter example: Drupal). 

But let's talk about the templating. The routing? Amazing. Clear, sensible, simple: page.php -- need something special? Fine: page-about.php. single.php -- for a portfolio entry? single-portfolio.php. So far, so simple.

Let's open up that single.php.

Ahhh!!! Old Spagettii factory.

[[Old Spagettii factory]]

This is where the whole thing falls apart. At Upstatement, this is also where the code goes into the hands of front-end designer/developers: a group of HTML/CSS experts, but they don't have an expert's grasp of PHP (and that's okay, it's not their job).

What we need is a way to connect their HTML to WordPress. A templating languague! Let's go through some options. Here's what I'm looking for: powerful -- I can do whatever I want. And it's go to be beautiful. Why does that matter? 

Handlebars
Lots of flexibility and documentation. Beautiful syntax. 

Mustache (PHP support, but way too limited); 

== MVC ==
Mis-en-plas
…french for "cut up all your shit before you start cooking"