### Timber
	#### get_posts($query, $PostClass = 'TimberPost')


	#### loop_to_posts($PostClass = 'TimberPost')

	#### loop_to_ids()
	Takes the WordPress loop and translates it into post IDS

	##### returns
	(array)

	###### example
	``` array(3214, 3200, 3199, 3197, 3188); ```

	#### get_context
	Returns a basic context object with:
	* ['http_host'] = 'http://mywordpresssite.com';
	* ['wp_title'] = "Jared's Site";
	* ['wp_head'] = the output from wp_head();
	* ['wp_footer'] = the output of wp_footer();
	* ['wp_nav_menu'] = <ul><li>Whatever HTML is rendered from your nav menu '</li></ul>';

	#### get_wp_footer

	#### get_wp_head


### TimberCore
### TimberPost extends TimberCore
####

### TimberComment extends TimberCore
### TimberImage extends TimberCore
### TimberTerm extends TimberCore
### TimberUser extends TimberCore

TimberUtils
