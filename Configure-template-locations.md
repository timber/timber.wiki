You can set arbitrary locations for your twig files with...

```
Timber::$locations = '/Users/jared/Sandbox/templates';
```

If you don't like the default `views` directory (which by default resides in your theme folder) you can change that to. Let's say I want to use `wp-content/themes/my-theme/twigs`...

```
Timber::$dirname = `twigs`;
```