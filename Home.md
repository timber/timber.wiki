<a href="http://imgur.com/gy169Po"><img src="http://i.imgur.com/gy169Po.jpg" title="Hosted by imgur.com"/></a>

### How to...
* **[Video Tutorials](wiki/Video-Tutorials)**
* [Getting Started Pt. 1: Setup](wiki/Getting-Started:-Setup)
* [Getting Started Pt. 2: Themeing](wiki/getting-started)

### Cookbooks
* [Add a Sidebar](wiki/sidebar)
* [Do Custom Routing](wiki/routes)
* [Do Stuff with Images](wiki/image-cookbook)
* [Do Stuff with Text](wiki/Text-Cookbook)
* [Work with Advanced Custom Fields](wiki/ACF-Cookbook)
* [Work with Other Plugins and WP Functions](wiki/WP-Integration)

### Reference Documentation
* [Twig Docs (offsite)](http://twig.sensiolabs.org/documentation)
* [Timber](wiki/Timber-docs)
* [TimberPost](wiki/TimberPost)
* [TimberImage](wiki/TimberImage)
* [TimberMenu](wiki/TimberMenu)
* [TimberUser](wiki/TimberUser)

## Notes
* [Boston WordPress Meetup Talk](wiki/Presentation)
* [[Unit Testing]]

### Index

##### Timber
- [Timber::get_context](wiki/Timber-docs/#get_context)
Get the starter object to build a template in PHP
- [Timber::get_posts](wiki/Timber-docs/#get_posts)
Get an array of [TimberPosts](wiki/TimberPost)
- [Timber::get_post](wiki/Timber-docs/#get_post)
Get a WordPress Post as a [TimberPost](wiki/TimberPost)
- [Timber::get_sidebar](wiki/Timber-docs/#get_sidebar)
Get a sidebar and display it
- [Timber::render](wiki/Timber-docs/#render)
Render out a template into HTML

##### TimberPost
- [get_author](wiki/TimberPost#get_author)
Get a [TimberUser](wiki/TimberUser) object of the post's author
- [get_children](wiki/TimberPost#get_children)
Get any children of the post as an array of [TimberPosts](wiki/TimberPost)
- [get_content](wiki/TimberPost#get_content)
Get the content of the post with shortcodes automatic paragraph breaks processed.
- [get_comments](wiki/TimberPost#get_comments)
Get an array of the comments from a post as [TimberComments]
- [get_display_date](wiki/TimberPost#get_display_date)
- [get_link](wiki/TimberPost#get_link)
- [get_parent](wiki/TimberPost#get_parent)
- [get_preview](wiki/TimberPost#get_preview)
- [get_terms](wiki/TimberPost#get_terms)
- [get_thumbnail](wiki/TimberPost#get_thumbnail)