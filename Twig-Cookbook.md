## Using Twig vars in live type
* Imagine this scenario, I let the users set this in the Admin panel:
```
Copyright {{year}} by Upstatement, LLC. All Rights Reserved
```
But on the site I want it to render as:
```
Copyright 2013 by Upstatement, LLC. All Rights Reserved
```
Ready? There are a bunch of ways, but my favorite is:

#### In your PHP file
```php
$data['year'] = date('Y');
$data['copyright] = "Copyright {{year}} by Upstatement, LLC. All Rights Reserved";
render_twig('footer.html', $data);
```

#### In your HTML file (let's say **footer.html**)
```html
{% include template_from_string(copyright) %}
```

## Includes
### Simple include
```
{% include "footer.html" %}
```
#### Notes
* Make sure your file actually exists or you're going to have a bad time
* Timber will look in your ```child-theme/views``` directory first, then ```timber/views``` directory
* Don't forget the quote marks!

### Dynamic includes
Use a variable to determine the included file!
```html
{% include ['blocks/block-'~block.slug~'.html', 'blank.html'] %}
```

#### Huh?
* You're telling Twig to include an array of files
* Same rules as above
* ~ (tilda) is what twig uses to concatenate a string with your variable
* **blank.html**? This is so that if Twig can't find your file ("block/block-undefined.html") it will fallback to a blank file (which is included in ```timber/views/blank.html```) instead of throwing an error.
* Purists may scoff, but I like it. You can of course, omit and use another fallback or none at all 