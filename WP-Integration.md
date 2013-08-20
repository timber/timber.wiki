Timber plays nice with your existing WordPress setup. You can still use other plugins, etc. Here's a rundown of the key points:

### Scripts + Stylesheets
What happened to `wp_head()` and `wp_footer()`? Don't worry, they haven't gone away. In fact, they have a home now in the `Timber::get_context()` object. When you setup your PHP file, you should do something like this:

```
/* single.php */
$data = Timber::get_context();
$data['post'] = new TimberPost();
Timber::render('single.twig', $data);
```

Now in the corresponding Twig file:

```
{# single.twig #}
<html>
<head>
<!-- Add whatever you need in the head, and then...-->
{{wp_head}}
</head>
<!-- etc... -->

<footer>
Copyright &copy; {{"now"|date('Y')}}
</footer>
{{wp_footer}}
</body>
</html>
```

WordPress will inject whatever output had been loaded into `wp_head()` and `wp_footer()` through these variables.


