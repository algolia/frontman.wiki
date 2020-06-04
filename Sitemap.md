The sitemap is the core of the Frontman application. It holds every page on your site.

The sitemap is a [`SitemapTree`][sitemap], and every node on the sitemap is itself a [`SitemapTree`][sitemap] too.

A [`SitemapTree`][sitemap] can have many [`SitemapTree`s][sitemap], and one or zero [`Resource`s][resource].
Consider a site with the following pages:
* `/about/people/`
* `/about/people/jane/`
* `/about/people/joe/`

The [`SitemapTree`][sitemap] for the URL `/about/` contains one [`SitemapTree`][sitemap] (`/about/people/`). It does not contain a [`Resource`][resource], because there is no page at `/about/` in the given example. The [`SitemapTree`][sitemap] for `/about/people/` contains a [`Resource`][resource] (the page itself), and two [`SitemapTree`s][sitemap] (`/about/people/jane/` and `/about/people/joe/`).

There are two ways to access a [`SitemapTree`][sitemap] from the sitemap:
* At the class level, we have a static hash of URLs and their associated [`SitemapTree`s][sitemap]. This access level is useful when trying to access a URL directly regardless of the [`SitemapTree`s][sitemap] of the current page.
  ```ruby
  sitemap = Frontman::App.instance.sitemap_tree.from_url('/about/')
  ```
* At the instance level, we have a children property that lets you traverse the entire hierarchy of a specific [`SitemapTree`][sitemap]. This access level is useful when we want to render a set of nodes belonging to a specific [`SitemapTree`][sitemap].
  ```ruby
  current_tree.children.each do |child|
    puts child.resource.path
  end
  ```


[resource]: https://github.com/algolia/frontman/blob/master/lib/frontman/resource.rb
[sitemap]: https://github.com/algolia/frontman/blob/master/lib/frontman/sitemap_tree.rb