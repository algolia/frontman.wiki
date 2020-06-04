### Building your site
After you are happy with your changes, you can generate the HTML for all your pages by using the following command:
```sh
bundle exec frontman build
```

This will build all your pages and place the generated HTML in the `build/` folder at the root of your project. 
To improve performance, Frontman builds your pages in parallel by default. 
To build your pages synchronously, simply append the `--sync` option:
```sh
bundle exec frontman build --sync
``` 

Please note that by default, Frontman does **not** generate your assets.
You can [add an external asset pipeline](https://github.com/algolia/frontman/wiki/External-assets-pipeline) to Frontman so it will generate the assets for you.

After you build your pages and assets, they are ready for deployment to your platform of choice. 