This is the simplest setup to be able to do experiments with Abrantes in your website. You can **add it to all pages of your website** but, if you can't or don't want to, it should be at least in any page where:

- The user enters the experiment
- There's changes that are part of the experiment
- Where you want to measure anything related to the experiment

## Your Google Analytics 4 ID

First get your Google Analytics 4 ID. Should be something like for example G-XXXXXXXXXX. You can obtain this ID in Admin > Property > Data streams > Your website data stream > Measurement ID

## In the `head`

This script must be in the `<head>`. Replace `[ANALYTICS_ID]` bellow by your Google Analytics 4 ID.

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=[ANALYTICS_ID]"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag() { dataLayer.push(arguments); }
    gtag('js', new Date());
    // Add the params here instead of in gtag config
    window.gtagParams = {

    };
</script>
```