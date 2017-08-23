⚠️⚠️⚠️

**This page is deprecated! Check out the the [Timber\Image](https://timber.github.io/docs/reference/timber-image/) reference in the official documentation.**

⚠️⚠️⚠️

- [Overview](TimberImage#overview)
- [Initialize](TimberImage#initialize)
- [Properties](TimberImage#properties)
- [Methods](TimberImage#methods)
- [Filters](TimberImage#relevant-filters)

### Overview
This is used throughout Timber to represent images retrived from WordPress. When working with Timber, it might be represented with something like this:

##### `single.php`

```php
$context = Timber::get_context();
$post = new TimberPost();
$context['post'] = $post;

/* lets say you have an alternate large 'cover image' for your post stored in a custom field which returns an image ID */
$cover_image_id = $post->cover_image;
$context['cover_image'] = new TimberImage($cover_image_id);
Timber::render('single.twig', $context);
```

##### `single.twig`
```html
<article>
    <img src="{{cover_image.get_url}}" class="cover-image" />
    <h1 class="headline">{{post.post_title}}</h1>
    <div class="body">
        {{post.get_content}}
    </div>
</article>
```

## Initialize
#### new TimberImage();
You can pass it an ID number
###### `$myImage = new TimberImage(552)`

Or send it a URL to an image
###### `$myImage = new TimberImage('http://google.com/logo.jpg')`


## Properties

It comes with all the fields you would expect from the WordPress database, all of which can be retrived in a twig template with {{my_image.whatever}}

```
ID                  // ID of the attachment
caption             // text of caption
width               // width of image file, in pixels
height              // height of image file, in pixels
post_author         // ID of the post author
post_date           // timestamp in local time
post_date_gmt       // timestamp in gmt time
post_parent         // ID of the post that uses this image
post_modified       // timestamp in local time
post_modified_gmt   // timestatmp in gmt time
```

A handy way to see what's stored is to do `{{my_image|print_r}}` which will give you a print_r on that object

## Methods

### Definitions
- [src](TimberImage#src)
- [get_path](TimberImage#get_path)

#### src

###### Usage
```
<h1>{{post.post_title}}</h1>
<img src="{{post.get_thumbnail.src}}" />
```

###### Returns:
**String** the src of the image

### Relevant Filters

These filters will help you get the most mileage out of TimberImage (though they can be performed on any valid image src). They use WordPress's built-in image resizing which will save the resulting image to your uploads directory. These are only processed once; subsequently the resize filter will see that the file exists in /uploads and use that file directly.

#### resize
##### `src|resize($width, $height = 0, $crop = 'default')`
This will resize your image to whatever you define. If you give it values that don't match the aspect ratio it will crop the image (as opposed to squish it).

###### Usage:
```html
<img src="{{post.get_thumbnail.src|resize(600, 400)}}" />
```
This will resize the image to 600 x 400 pixels.

```html
<img src="{{post.get_thumbnail.src|resize(600)}}" />
```
This will resize the image to 600 pixels wide. The height will be determined naturally based on preserving the image's aspect ratio.

```html
<img src="{{post.get_thumbnail.src|resize(600, 400, 'top')}}" />
```

This will resize the image to 600 x 400 pixels. In cropping it will crop starting from the top edge. The other cropping options are: `default`(which generally crops from the center, but in vertical situations has a bias toward preserving the top of the image), `center`, `top`, 'top-center', `bottom`, 'bottom-center', `left` and `right`.

###### Arguments
`$width`
Desired width of the image (required).
If width is equal to `0` (or `false`) width will be ignored and resize will be based on height.

`$height`
Desired height of the image. Defaults to '0' which tells Timber to ignore and just resize based on width.

#### letterbox
##### `src|letterbox($width, $height, $fillColor = '#000000')`
This will resize your image to whatever you define. If you give it values that don't match the aspect ratio it will crop the image (as opposed to squish it).

###### Usage:
```
<img src="{{post.get_thumbnail.src|letterbox(600, 400)}}" />
```
This will resize the image to 600 x 400 pixels. No cropping on the image will be be performed. Instead it will fit into a 600x400 pixel canvas and fill the background in with #000000 (the default).

```
<img src="{{cover_image.src|resize(600, 600, '#FFFFFF')}}" />
```
This will resize the image to 600 pixels wide and tall. Similar to above, no cropping is preformed. The image will be set inside of a 600x600 box and scaled to be as large as possible without cropping. This time the background will be white (3rd argument)

###### Arguments
`$width` 
Desired width of the image (required)

`$height`
Desired height of the image (required)

`$fillColor = '#000000'`
Fill color to use, defaults to true black.

* * * 

#### get_path

###### `get_path`

Gets the path of the image's *permalink page.* If you want to get the path of the image's source, you should use [`src`](TimberImage#src)