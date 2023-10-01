**Experimental, not ready for production yet!**

- Redirect experiments made with Abrantes must always use 100% of the traffic.
- The best way to create a redirect experiment is to create an empty html page from **[this example](https://github.com/osvik/abrantes/blob/main/examples/redirect.html)**. Let's call it the entry page.
- This entry page should be the landing page url for the experiment and it must be placed in the same domain or subdomain as all the variants of the experiment.
- The variants should not be linked directly, except from the entry page, because the entry page is much faster distributing traffic and it does not produce flickering.
- Each variant should also contain the code that configures the experiment. This code must be crafted to prevent errors in case the user enters directly to one of the variant pages. This is generally obtainable by creating the same redirects in variant pages as in the entry page (except you don't redirect a page to itself).
