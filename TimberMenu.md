- [Overview](TimberMenu#overview)
- [Initialize](TimberMenu#initialize)
- [Properties](TimberMenu#properties)
- [Methods](TimberMenu#methods)

### Overview
This is used in Timber to represent menus retrived from WordPress using the built-in Menus tool. When working with Timber, it might be represented with something like this: (this is a pretty advanced example, but it gives you a peak into how frakkin' powerful this is).

##### `functions.php`

```php
register_nav_menus(array(
				'primary' => 'Primary Navigation',
				'site-tools' => 'Site Tools'
			));

class MyTheme extends Timber {

	static function get_context(){
		$context = parent::get_context();
		$context['header'] = array();
		$context['header']['menu'] = new TimberMenu('primary');
		return $context;
	}
}
```

##### `index.php` (or any file)
```php
/* instead of retrieving the default context for Timber, 
we're substituting our own which extends it */
$context = MyTheme::get_context();
$context['posts'] = Timber::get_posts();
Timber::render('index.twig', $context);
```

##### 'index.twig'
```html
<nav>
	<ul class="main-nav">
		{% for item in header.menu.get_items %}
            <li class="nav-main-item"><a class="nav-main-link" href="{{item.get_path}}">{{item.title}}</a>
            {% if item.get_children %}
            	<ul class="nav-drop">
                {% for child in item.get_children %}
                    <li class="nav-drop-item"><a href="{{child.get_path}}">{{child.title}}</a></li>
                {% endfor %}
                </ul>
            {% endif %}
		{% endfor %}
	</ul>
</nav>
```

## Initialize
#### new TimberMenu('site-tools');
You pass it the slug of the menu you want to use.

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
