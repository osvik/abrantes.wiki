Sometimes you may need to define an experiment before an element is available in the DOM. For example when you define the experiment in a Wordpress html block and the changed elements aren't created yet.

Abrantes provides the `waitFor`method to do the changes only after the element is loaded. Please see the **[example](https://github.com/osvik/abrantes/blob/main/examples/waitFor.html#L35-L54)** for more information.

```javascript
// Variant 1 (changes are made only after the element is available)
function () {
    MyTest.waitFor("#bigH1",  () => {
        document.getElementById("bigH1").innerText = "MyTest Variant 1";
    });
}
```

You can use multiple `waitFor` to wait for different DOM elements.
