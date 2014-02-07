Timber's objects like `TimberPost`, `TimberTerm`, etc. are a great starting point to build your own subclass from. For example, on this project each post was a part of an "issue" of a magazine. I wanted an easy way to reference the issue in the twig file:

```
<h1>{{post.title}}</h1>
<h3>From the {{post.issue.title}} issue</h3>
```

Of course, `TimberPost` has no built-in concept of an issue. So we're going to extend TimberPost to give it one...

```
<?php
class MyPost extends TimberPost {


}