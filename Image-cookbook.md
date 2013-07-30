With Timber, images attached to a post's thumbnail field ("Featured Image" in the admin) will automatically get interpreted as TimberImages. In your templates you can access them via:

```
{{post.thumbnail}}
```

To use an image in a tag, it's pretty damn easy:

```
<img src="{{post.thumbnail.src}}" class="my-thumb-class" alt="Image for {{post.title}}" />
```

Want to resize an image? Easy!
```
<img src="{{post.thumbnail.src|resize(300, 200)" />
```

The first parameter is `width` the second is `height` (but it's optional) so if you don't know the height but just want to scale proportionally:
```
<img src="{{post.thumbnail.src|resize(640)" />
```
