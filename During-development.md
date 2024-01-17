During development it is recommended to use an all-in-one symbols stylesheet for the following reasons: 

- to decrease the number of requests sent to fonts.googleapis.com. 
- to make page reload faster on changes.
- to have a better icons availability experience.

Here's what you should have in your `index.html`:
```html
<head>
  <link
    id="symbols"
    rel="stylesheet"
    href="https://fonts.googleapis.com/icon?family=Material+Symbols+Outlined"
  />
</head>
```

⚠️ Notice the `id="symbols"` attribute which is **required** so the plugin understands that this link needs to be minified later!

_(There is also a local stylesheet you can use when [Working offline](https://github.com/vdegenne/rollup-plugin-md-icon/wiki/Working-offline))_
