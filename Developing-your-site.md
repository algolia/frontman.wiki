## Starting a development server

To start a development server and preview your site, run the following command:

```sh
bundle exec frontman serve
```

## Modifying content

By default, all files in your `source/` folder are considered pages. During development, Frontman watches this directory for changes, and automatically applies them without having to restart the server.

When you add a page, the URL of this page matches its file path. For example, the URL for the file `source/about.md` is `/about/index.html`, making it accessible at `/about/`.

Each source file can have multiple extensions, which Frontman compiles in reverse order. For example, if you have a `source/posts.html.md.erb` file, Frontman _first_ parses and compiles the ERB in the file, then the Markdown. The last extension is the one Frontman uses for the destination format. In this example, the final file is `posts.html`.

## Static content
If your site has static content, such as images, you want them to be available through the Frontman server. By default, Frontman looks in the `public/` directory from the root of your project, if it exists. You can change the folder containing your static assets by setting the `:public_dir` configuration in your `config.rb`.

```ruby
Frontman::Config.set :public_dir, '.tmp/dist/'
```

## Reusing content

To reuse content across multiple pages, you can use [data files](https://github.com/algolia/frontman/wiki/Data-files) and/or [partials](https://github.com/algolia/frontman/wiki/Partials).