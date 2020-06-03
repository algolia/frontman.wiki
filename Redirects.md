For SEO purposes, it might be a good idea to redirect pages you delete to a new URL, or to redirect an old URL to the new one if you rename it.

You can simply add redirects from your `config.rb` file with the `add_redirect` method.

```ruby
add_redirect('/from-url/', '/to-url/')
```

Please note that this will redirect your users using the HTML meta tags. For SEO purposes, it is best if you let your server (or the platform where you host your static site) return a [`301` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301) too.