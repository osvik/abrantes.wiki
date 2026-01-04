Abrantes can not include all use cases in the core script, because it would be too large and loose performance with unnecessary features. Instead it uses **[plugins](https://github.com/osvik/abrantes/tree/main/plugins)** to add tool-specific functionality.

## How to create your custom build

Select the plugins you need and edit the plugin paths in the [gulpfile](https://github.com/osvik/abrantes/blob/main/gulpfile.js#L24-L30):

Then concatenate the plugins to the core `Abrantes.js` file and render `ÀbrantesPlus.js` with:

```bash
gulp init
```

To minify `ÀbrantesPlus.js`into `ÀbrantesPlus.min.js` use:

```bash
gulp minify
```

Note: You can use a git branch to be able to fetch updates from `main` and merge them with your changes.

## How to write your own plugin

As an example you can see the [plugin to use Google Tag Manager](https://github.com/osvik/abrantes/blob/main/plugins/add2DL.js). You can write your own plugins using the same structure as this example.