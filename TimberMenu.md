- [Overview](TimberMenu#overview)
- [Initialize](TimberMenu#initialize)
- [Properties](TimberMenu#properties)
- [Methods](TimberMenu#methods)

### Overview
This is used in Timber to represent menus retrived from WordPress using the built-in Menus tool. When working with Timber, it might be represented with something like this:

##### `functions.php`

```php

add_filter('timber_context', 'add_to_context');
function add_to_context($data){
	/* this is where you can add your own data to Timber's context object */
	$data['qux'] = 'I am a value set in your functions.php file';
	$data['menu'] = new TimberMenu();
	return $data;
}
```

##### `index.php` (or any file)
```php
/* Since you want a menu on every page, I added it to the universal Timber context
via the functions.php file. But you could do it in each PHP file if you find that too confusing */
$context = Timber::get_context();
$context['posts'] = Timber::get_posts();
Timber::render('index.twig', $context);
```

##### `index.twig` (or maybe inside a common file like `base.twig` or `header.twig`)
```html
<nav>
	<ul class="main-nav">
	    {% for item in menu.get_items %}
                <li class="nav-main-item {{item.class}} {{item.current ? 'custom-current-item-class'}}"><a class="nav-main-link" href="{{item.get_path}}">{{item.title}}</a>
                    {% if item.get_children %}
            	        <ul class="nav-drop">
                          {% for child in item.get_children %}
                            <li class="nav-drop-item"><a href="{{child.get_path}}">{{child.title}}</a></li>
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
**Array** of [TimberMenuItems](wiki/TimberMenuItem)