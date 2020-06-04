Partials allow you to reuse components across your website without having to duplicate the same logic numerous times. They are files that typically live in the `views/partials/` directory of your project. 


## Using partials
You can use partials in any of your templates by calling the `partial` method. It takes two parameters:
* `template` - Required. The path to your partial, relative from the partials directory.
* `data` - Optional. A hash with variables to expose to the partial. Please note that the partial is aware of all the variables that are available from your template!

For example, to render the partial `views/partials/videos/youtube.haml`, you can use the following code:

```ruby
partial('videos/youtube.erb', :video_code => 'dQw4w9WgXcQ')
```

You can also wrap the data in a `:locals` key, like this:

```ruby
partial('videos/youtube.erb', :locals => { :video_code => 'dQw4w9WgXcQ' })
```

In both cases, you can use the data as variables in your partials. For example, your `views/partials/videos/youtube.erb` file can access them like this:
```erb
<a href="https://www.youtube.com/watch?v=<%= video_code %>">Open the video</a>
```

## Templating languages
Partials, like all your pages, can leverage all the [templating languages](https://github.com/algolia/frontman/wiki/Templating-languages) Frontman supports. Just be sure to include all the extensions in the partials name, so that we can associate the correct templating language with your partial.

## Misc
If you want to change the directory in which we can find partials, you can set the `:partials_dir` config value in your `config.rb` to point to the correct directory.

```ruby
Frontman::Config.set(:partials_dir, 'custom/directory/')
```