### Menus
In Timber you can retrive data from WordPress's built-in Menus tool. Here's how to get started:

```php
$data = Timber::get_context();
$menuId = 6; //the ID of the menu
$menuId = 'my-menu-slug';
$data['my_main_nav'] = new TimberMenu($menuId);
Timber::render('index.twig', $data);
```

