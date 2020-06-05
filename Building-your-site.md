Once you're happy with your changes, you can generate the HTML for all your pages by executing the following command:

```sh
bundle exec frontman build
```

This builds the entire site and places the generated HTML in a `build/` folder at the root of your project. To improve performance when building many pages, Frontman builds in parallel by default.

To build your pages synchronously, you can use the `--sync` option:

```sh
bundle exec frontman build --sync
``` 

By default, Frontman doesn't generate your assets (e.g., images, CSS, JavaScript). You can [add an external assets pipeline](https://github.com/algolia/frontman/wiki/External-assets-pipeline) to Frontman so it generates the assets when building the site.

Once you've built your pages and assets, they are ready for deployment to the platform of choice.