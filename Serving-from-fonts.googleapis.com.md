The main idea is to convert the link in our final html to include only the icons we need. Here's an example using [`@web/rollup-plugin-html`](https://modern-web.dev/docs/building/rollup-plugin-html/) but you can use any tools you like for html transformation:

```js
import {mdIcon, transformSymbolsLink} from 'rollup-plugin-md-icon';
import {rollupPluginHTML as html} from '@web/rollup-plugin-html';

const DEV = process.env.NODE_ENV == 'DEV';

export default {
  plugins: [
    mdIcon(),
    html({
      transformHtml: (html) => {
        return DEV ? html : transformSymbolsLink(html);
      },
    }),
  ],
};
```
_Explanation: During dev (`NODE_ENV=DEV rollup -c`) we do not transform anything but update the link at build time._
