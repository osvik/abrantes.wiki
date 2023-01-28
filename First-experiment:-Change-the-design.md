After you have [set up your site to do experiments with Abrantes](https://github.com/osvik/abrantes/wiki/Simple-setup-with-Google-Analytics-4), you can start your first experiment. This will help you to start understanding how Abrantes works.

In this first experiment we'll have a page with a header and a paragraph. We want to test what happens if we increase or decrease the text size. For this we'll create two variants: variant-1 with bigger text and variant-2 with smaller text.

## The html and the css

First the html is:

```html
<h1>Lorem ipsum</h1>

<p>Consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
    veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor
    in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat
    cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
```

Now we'll add the css for the two variants to the page. As Abrantes will add a class name to the `<body>` tag identifying the variant, the CSS is:

```html
<style>
    .variant-1 h1 {
        font-size: 2.5rem;
    }

    .variant-1 p {
        font-size: 1.5rem;
    }

    .variant-2 h1 {
        font-size: 1.7rem;
    }

    .variant-2 p {
        font-size: 0.8rem;
    }
</style>
```

Please note the CSS can be in a .css file linked inside the `<head>`. This makes a lot of sense for CSS that's being applied to many pages or for larger changes in CSS. CSS can become larger specially if you use media queries to experiment with specific design for certain screen sizes or types of device.

