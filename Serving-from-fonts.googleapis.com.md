The main idea is to convert the link in our final html to include only the icons we need. Here's an example using [`@web/rollup-plugin-html`](https://modern-web.dev/docs/building/rollup-plugin-html/) but you can use any tools you like for html transformation:

```js
import {mdIcon, minifySymbolsLink} from 'rollup-plugin-md-icon';
import {rollupPluginHTML as html} from '@web/rollup-plugin-html';

const DEV = process.env.NODE_ENV == 'DEV';

export default {
  plugins: [
    DEV
      ? html() // no plugin, no transformation during dev
      : [mdIcon(), html({ transformHtml: minifySymbolsLink })]
  ]
}
```

You can use `NODE_ENV=DEV rollup -cw` for development and `rollup -c` for building.  
The environment variable allows us to use a [all-in-one symbols stylesheet](https://github.com/vdegenne/rollup-plugin-md-icon/wiki/During-development) only during development and minify the link at build time.