⚠️⚠️⚠️

**This page is deprecated! Check out the [Timber\User](https://timber.github.io/docs/reference/timber-user/) reference in the official documentation.**

⚠️⚠️⚠️

- [Overview](TimberUser#overview)
- [Initialize](TimberUser#initialize)
- [Properties](TimberUser#properties)
- [Methods](TimberUser#methods)

### Overview
This is used in Timber to represent users retrived from WordPress. You can call `$my_user = new TimberUser(123);` directly, or access it through the [get_author](TimberPost#get_author) method of [TimberPost](TimberPost).

##### `single.twig`

```html
<h1 class="headline">{{post.post_title}}</h1>
<p class="byline">By <a href="{{post.get_author.get_link}}">{{post.get_author.name}}</a></p>
```

### Initialize
#### `new TimberUser();`
When sent without argument, Timber assumes you're talking about the current logged-in user.

#### `new TimberUser(123);`
This will generate a new TimberUser based on a user with ID #123. You can safely use this in or out of the loop.

### Properties
```
ID		    // ID of user
first_name	    // First name of user
last_name	    // Last name of user
{{custom_field}}    // whatever custom field you've added (in the user_meta table)
name 		    // Name to display to users
slug                // Slug of the user
avatar              // URL of user's avatar
description         // The user bio
```

## Methods

### Definitions
- [link](TimberUser#link)

#### link
###### `link()`

###### Usage:
```html
<p>View author: <a href="{{user.link}}">{{user.name}}</a></p>
```

###### Returns:
**String** absolute path to author profile `http://example.org/author/lincoln`


