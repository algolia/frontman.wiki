The sitemap is the spine of the Frontman application. It holds every page of your site.

The sitemap is a [`SitemapTree`][sitemap], and every node on the sitemap is a [`SitemapTree`][sitemap] as well.

A [`SitemapTree`][sitemap] can have many [`SitemapTree`s][sitemap], and one or zero [`Resource`s][resource].
Consider a site with the following pages:
* `/about/people/`
* `/about/people/idris/`
* `/about/people/naomi/`

The node for `/about/` contains one [`SitemapTree`][sitemap] (`/about/people/`) and no [`Resource`][resource], because there is no page at `/about/`.

The node for `/about/people/` contains a [`Resource`][resource] (the page itself), and two [`SitemapTree`s][sitemap] (`/about/people/idris/` and `/about/people/naomi/`).

There are two ways to access a node from the sitemap:
* At the class level, Frontman has a static hash of URLs and their associated [`SitemapTree`s][sitemap]. This access level is useful when trying to access a URL directly, regardless of what [`SitemapTree`s][sitemap] the current page belongs to.

  ```ruby
  sitemap = Frontman::App.instance.sitemap_tree.from_url('/about/')
  ```
* At the instance level, Frontman provides a child property that lets you traverse the entire hierarchy of a specific [`SitemapTree`][sitemap]. This access level is useful when you want to render a set of nodes belonging to a specific [`SitemapTree`][sitemap].

  ```ruby
  current_tree.children.each do |child|
    puts child.resource.path
  end
  ```

[resource]: https://github.com/algolia/frontman/blob/master/lib/frontman/resource.rb
[sitemap]: https://github.com/algolia/frontman/blob/master/lib/frontman/sitemap_tree.rb