## General Filters

#### excerpt

#### function

#### path

#### pretags

#### sanitize

Converts Titles like this into `titles-like-this`

###### Twig:
```
{{post.title|sanitize}}
```

###### Output:
```
my-awesome-post
```

#### shortcodes

#### time_ago

#### twitterfy

Adds links like a tweet for web links, emails, #tags and @names

###### Twig:

```
<article class="tweet">
	{{post.mytweet|wpautop}}
</article>
```

###### Output:
```
<article class="tweet">
	Where can we get the right blueprint paper to design good logos? <a href="http://t.co/Gvj8tFmS0Q">http://t.co/Gvj8tFmS0Q</a> <a href="http://twitter.com/oatcreative">@oatcreative</a>
</article>
```

#### twitterify
Same thing, slight spelling variation


#### wpautop
Adds paragraph breaks to new lines

###### Twig:
```
<div class="body">
	{{post.custom_text_area|wpautop}}
</div>
```

###### Output:
```
<div class="body">
	<p>Sinatra said, "What do you do?"</p>
	<p>"I'm a plumber," Ellison said.</p>
	"No, no, he's not," another young man quickly yelled from across the table. "He wrote The Oscar."</p>
	<p>"Oh, yeah," Sinatra said, "well I've seen it, and it's a piece of crap."</p>
</div>
```