## render_twig

### render_twig($filenames, $data = array(), $render = true)
* **$filenames:** a string or array of strings of what HTML/Twig files to render. These are always relative to the ```/views``` directory inside your theme.
* **$data:** a multidimensional array or object holding the context (data) for the template
* **$render:** boolean. Whether to output the result or return it

#### Examples:
* ```render_twig('index.html', $data);```

* ```render_twig(array('tease-portfolio.html', 'tease.html'), $data, false);```