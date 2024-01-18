For this strategy we will need to download the fonts and transform the html during build time. In this example we use [`@web/rollup-plugin-html`](https://modern-web.dev/docs/building/rollup-plugin-html/), however you can use any html transformation logic you want:

`rollup.config.js`:
```js
import {mdIcon, replaceSymbolsLink} from 'rollup-plugin-md-icon';
import {rollupPluginHTML as html} from '@web/rollup-plugin-html';

const DEV = process.env.NODE_ENV == 'DEV';

export default {
  plugins: [
    DEV
      ? html()
      : [
          mdIcon({ symbols: {} }),
          html({
            transformHtml: (html) =>
              replaceSymbolsLink(
                html,
                '<link rel="stylesheet" href="/material-symbols.css">',
              ),
          }),
        ],
  ],
};
```
Setting `symbols` to an empty object is enough to instruct the plugin to download the fonts locally.  
Using `DEV` environment variable in this configuration allows us to use an [all-in-one symbols stylesheet](https://github.com/vdegenne/rollup-plugin-md-icon/wiki/During-development) during development. We only download and transform html during actual build time.

If having the files during development is not an option for you, see [Downloading fonts during development](https://github.com/vdegenne/rollup-plugin-md-icon/wiki/Serving-fonts-locally#downloading-fonts-during-development)

### `symbols: {}`

By default files are downloaded under `dist` directory:
- `dist/material-symbols.css`: The stylesheet to include in your page to load the font.
- `dist/material-symbols.woff2`: The font containing the set of icons your app needs.

You can customize the paths respectively, e.g.:
```js
mdIcon({
  symbols: {
    stylesheetPath: 'assets/symbols.css',
    fontPath: 'assets/symbols.woff2'
  }
})
```


## Downloading fonts during development

If you don't mind downloading the fonts every time you add or remove icons in your sources, then the above configuration can be simplified to:
```js
import {mdIcon} from 'rollup-plugin-md-icon';

export default {
  plugins: [
    mdIcon({
      symbols: {}
    })
  ],
};
```
the link in `index.html` also needs to be updated to point to the location of the static stylesheet:
```html
<head>
  <link rel="stylesheet" href="/material-symbols.css">
</head>
```

This is not recommended for two reasons:
  - This can send too much requests over the network.
  - The browser will not always update the cached font, which means you'll have to manually hard reload the page to see the new icons.

It's best to avoid this configuration if you can, **however** downloading files locally during development is sometimes required, for example if you want to bundle the stylesheet in your JavaScript using CSS modules. [Here](https://github.com/vdegenne/rollup-plugin-md-icon/tree/main/example) is one example of how this use case can be implemented.
</details>

