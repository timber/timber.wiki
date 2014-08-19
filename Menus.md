### Menus
In Timber you can retrive data from WordPress's built-in Menus tool. Here's how to get started:

```
$data = Timber::get_context();
$data['my_main_nav'] = new TimberMenu([menuId]);
Timber::render('index.twig', $data);
```

