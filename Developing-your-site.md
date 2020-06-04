## Starting a development server
To start a development server with a preview of your site, run the following command:
```sh
bundle exec frontman serve
```

## Modifying content
By default, all files in your `source` folder are considered pages. 
During development, Frontman will watch this directory for changes, and automatically apply the changes without having to restart the server.
When you add a page, the URL of this page will match the file path. For example, the URL for the file `source/about.md` will be `/about/index.html`, and therefore be accessible through `/about/`.

Each source file can have multiple extensions, and Frontman will render each extension in reverse order. 
For example, if you have a `source/posts.md.erb` file, Frontman will _first_ parse the ERB in your file, and the markdown after that.

## Reusing content
To reuse content, you can place it in a YAML file in your `app_data` folder.