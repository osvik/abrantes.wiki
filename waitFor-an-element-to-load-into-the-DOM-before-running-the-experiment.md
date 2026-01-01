Sometimes you may have to define an experiment before an element is available in the DOM. This can happen for example in Wordpress by using the block editor in certain templates.

Abrantes provides the `waitFor`method to run the rendering after the element is loaded. Please see the **[example](https://github.com/osvik/abrantes/blob/main/examples/waitFor.html)** for more information.

In many cases waitFor will need to be used while defining the variants and rendering:

```javascript
// Variant 1, defined after waitFor to ensure the element is present
function () {
    MyTest.waitFor("#bigH1",  () => {
        document.getElementById("bigH1").innerText = "MyTest Variant 1";
    });
}

// Render the variant after waiting for an element to be available in the DOM
MyTest.waitFor("#bigH1", () => { 
    MyTest.renderVariant(); 
});
```

But you can also use it to wrap the entire test definition.

In some cases it might be better to wrap the test with a `DOMContentLoaded` event, specially if the test modifies multiple elements and all the elements are rendered with this event:

```javascript
document.addEventListener('DOMContentLoaded', function() {
    // Define the test here
});
```

Both approaches have their advantages and use cases.
