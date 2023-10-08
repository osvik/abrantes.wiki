If you use Hotjar and you have an enterprise account with the plus, business or scale plans you can integrate Abrantes with Hotjar.

The integration with Hotjar is optional and should be enabled or disabled using the [plugin](https://github.com/osvik/abrantes/blob/main/plugins/hotjar.js). See more about plugins [here](https://github.com/osvik/abrantes/wiki/Plugins).

This integration will allow you to tag heat maps and video recordings with a event containing the experiment + variant. Once you do this the tag becomes available in your filters both in recordings and heatmaps.

To add a tag you just have to call Hotjar at the end of the experiment code. For example:

```javascript
// Hotjar
MyTest.hotjar();
```

See the [Hotjar example](https://github.com/osvik/abrantes/blob/main/examples/hotjar.html) for more information.