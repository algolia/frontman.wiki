Helper methods are methods that are globally available in your templates. By default, Frontman ships with a few helper methods. It is also possible to [define custom helper methods](#custom-helper-methods).

## Default helper methods
### `current_tree`
This method returns the [`SitemapTree`](https://github.com/algolia/frontman/blob/master/lib/frontman/sitemap_tree.rb) belonging to the current page.

### `current_page`
This method returns the [`Resource`](https://github.com/algolia/frontman/blob/master/lib/frontman/resource.rb) belonging to the current page.

### `slugify`
This method converts any string into a slug.
```ruby
slugify('This is a String') # output: this-is-a-string
```

### `format_url`
This method formats the given relative URL into a pretty URL
```ruby
format_url('about/index.html') # output: /about/
format_url('/about') # output: /about/
```

### `render_markdown`
This method parses the given markdown string and converts it to HTML.
```ruby
render_markdown('# Hello world') # output: <h1 id=\"hello-world\">Hello world!</h1>
```

### `render_erb`
This method parses the given ERB string and executes the Ruby code in it. You can pass data to your template string as the second parameter.
```ruby
render_erb('<%= 'Hello ' + hello_to %>', hello_to: 'world') # output: Hello world
```


### `generate_id`
This method generates an id (anchor tag) from a given string. If an anchor tag appears multiple times _before_ calling [`reset_ids_generation`](#reset_ids_generation), a number will be appended to the last occurrences.
```
generate_id('Hello World') # output: hello-world
generate_id('Hello World') # output: hello-world-2
generate_id('Hello World') # output: hello-world-3
reset_ids_generation
generate_id('Hello World') # output: hello-world
```

### `reset_ids_generation`
This resets the counter of the number of times a specific id has appeared. Frontman automatically calls this method for every page to prevent incrementing the count when it is not needed.
```
generate_id('Hello World') # output: hello-world
generate_id('Hello World') # output: hello-world-2
reset_ids_generation
generate_id('Hello World') # output: hello-world
```

## Custom helper methods
You can define custom helper modules and make them available by registering them in your `config.rb`. All your helpers must be in a directory, and their filenames must end with `_helper.rb`. For example, imagine you define a `CustomHelper` module in `helpers/custom_helper.rb`.

```ruby
module CustomHelper
  def custom_method
    "Hello world!"
  end
end
```

You can register this helper, and all other helpers in the same directory, easily from your `config.rb`
```ruby
register_helpers(Frontman::Bootstrapper.find_helpers_in('helpers/'))
```

After you register your helpers, you can use the methods directly in your templates.
```erb
The custom method says: <%= custom_method %>
```

Please note that, because of this behavior, you should always have a unique method name across all your helpers!