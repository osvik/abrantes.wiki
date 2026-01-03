Abrantes can not include all use cases in the core script, because it would be too large and defeat the whole purpose. Instead it uses **[plugins](https://github.com/osvik/abrantes/tree/main/plugins)**. All tool-specific functionality is in a plugin, as Abrantes can be used with many tools.

As an example you can see the [plugin to track using Google Analytics 4](https://github.com/osvik/abrantes/blob/main/plugins/ga4-gtag.js) and gtag. You can write plugins using the same structure.

Use the `gulp` script to add the plugins in the [gulpfile](https://github.com/osvik/abrantes/blob/main/gulpfile.js):

To concatenate the plugins to the core `Abrantes.js` file and render `ÀbrantesPlus.js` use:

```bash
gulp init
```

To minify `ÀbrantesPlus.js`into `ÀbrantesPlus.min.js` use:

```bash
gulp minify
```
