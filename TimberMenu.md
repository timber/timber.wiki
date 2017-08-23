⚠️⚠️⚠️

**This page is deprecated! Check out the the [Timber\Menu](https://timber.github.io/docs/reference/timber-menu/) reference in the official documentation.**

⚠️⚠️⚠️

- [Overview](TimberMenu#overview)
- [Initialize](TimberMenu#initialize)
- [Properties](TimberMenu#properties)
- [Methods](TimberMenu#methods)

### Overview
In Timber, you can use TimberMenu() to make a standard WordPress menu available to the Twig template as an object you can loop through. And once the menu becomes available to the context, you can get items from it in a way that is a little smoother and more versatile than WordPress's wp_nav_menu. (You need never again rely on a crazy "Walker Function!")

The first thing to do is to initialize the menu using TimberMenu(). This will make the menu available as an object to work with in the context. (TimberMenu can include a WordPress menu slug or ID, or it can be sent with no parameter--and guess the right menu.)

##### `functions.php`

```php

add_filter('timber_context', 'add_to_context');
function add_to_context($data){
	/* So here you are adding data to Timber's context object, i.e... */
	$data['foo'] = 'I am some other typical value set in your functions.php file, unrelated to the menu';

	/* Now, in similar fashion, you add a Timber menu and send it along to the context. */
	$data['menu'] = new TimberMenu(); // This is where you can also send a WordPress menu slug or ID
	return $data;
}
```

##### `index.php` (or any file)
```php
/* Since you want a menu object available on every page, I added it to the universal Timber context
via the functions.php file. You could also this in each PHP file if you find that too confusing. */
$context = Timber::get_context();
$context['posts'] = Timber::get_posts();
Timber::render('index.twig', $context);
```

##### `index.twig` (or maybe inside a common file like `base.twig` or `header.twig`)
```html
<nav>
	<ul class="main-nav">
	    {% for item in menu.get_items %}
                <li class="nav-main-item {{item.classes | join(' ')}}"><a class="nav-main-link" href="{{item.get_link}}">{{item.title}}</a>
                    {% if item.get_children %}
            	        <ul class="nav-drop">
                          {% for child in item.get_children %}
                            <li class="nav-drop-item"><a href="{{child.get_link}}">{{child.title}}</a></li>
                          {% endfor %}
                        </ul>
                     {% endif %}
                </li>
	    {% endfor %}
	</ul>
</nav>
```

## Initialize
###### `new TimberMenu('site-tools');`
You pass it the slug of the menu you want to use.

###### `new TimberMenu(3);`
... or the ID number of the menu

###### `new TimberMenu("Primary Navigation");`
... or the proper name from the admin

###### `new TimberMenu('primary');`
... or the slug of the registered location

###### `new TimberMenu();`
... or pass _nothing_. This is good if you have only one menu; Timber will just grab what you got.

## Methods

### Definitions
- [get_items](TimberMenu#get_items)
- [{item}.get_children](TimberMenu#get_children)

#### get_items

###### Usage
```html
<ul class="main-nav">
{% for item in main_nav.get_items %}
    <li class="nav-main-item"><a class="nav-main-link" href="{{item.get_path}}">{{item.title}}</a>
{% endfor %}
</ul>
```

###### Returns:
**Array** of [TimberMenuItems](TimberMenuItem)

### Tips
- [Add items dynamically](https://github.com/jarednova/timber/issues/200)