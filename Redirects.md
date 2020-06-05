For SEO purposes, you might want to redirect pages that you rename or delete to a new URL.

Frontman lets you add redirects from your `config.rb` file with the `add_redirect` method.

```ruby
add_redirect('/from-url/', '/to-url/')
```

Note that Frontman generates HTML files for the old URLs and creates redirects with [HTML meta refresh](https://www.wikiwand.com/en/Meta_refresh) tags. For better SEO, you might want to let your server (or the platform where you host your static site) return a [`301` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301) as well.
