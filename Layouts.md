Layouts allow you to define shared HTML used by your pages. For example, your layout can contain your header and footer so that in the pages you create, and you can focus on just the content instead of including these elements.

## Defining layouts
By default, your pages do not get wrapped in a layout. You have to define the layout Frontman has to use to render your page. There are two ways to do this: globally (based on the URL), or with Frontmatter.

### Globally
You can define the layout for your pages globally, based on the URL structure. For example, if you have a blog and you want all the pages under `/posts/` to be rendered using the `views/layouts/blog_post.haml` template, you can register this layout in your `config.rb`:

```ruby
register_layout 'posts/*', 'views/layouts/blog_post.haml'
```

Note: we match the URLs with glob, so if you register a layout with '*' as the URL pattern, Frontman renders all pages with the layout you define.

### Frontmatter
In Frontmatter, you can define a `layout` key, with the **relative** path to your layout. By default, Frontman will look into the `views/layouts/` directory to find the layout.

```erb
title: This is my first blogpost
layout: blog_post.haml
```

The layout you define in Frontmatter takes precedence over the layout registered in your `config.rb`.

## Extending layouts

You can extend layouts by wrapping layout around the other using the `wrap_layout` method. Consider the following layouts in your project:

`views/layouts/main.haml`
```haml
%html
  %head
   %title
     My site
  %body
    = yield
```

`views/layouts/blog_post.haml`
```haml
= wrap_layout 'main.haml' do
  %article.content
    = yield
```

Now, imagine we have the following page in `source/posts/my-first-post.html.md`

```md
# Hello world
```

If we [register `blog_post.haml` as the layout for our posts](#globally), Frontman generates the following HTML for `my-first-post.html.md`.

```html
<html>
  <head>
    <title>My Site</title>
  </head>
  <body>
    <article class="content">
      <h1>Hello world</h1>
    </article>
  </body>
</html>
```

## Layout slots
Sometimes, we want to be able to forward data from our page to the layout we render it in. We can do this using the `yield_content`, `content_for?`, and `content_for` methods.

In your pages or layouts, you can define content for content slots using the `content_for` method, like this:

```erb
<% content_for :page_title, current_page.data.title %>
```

You can use the `content_for?` method to check if there is any content set for the slot.

```ruby
content_for? :page_title # false
content_for :page_title, 'Hello world!'
content_for? :page_title # true
```

Finally, in your layouts, you can use `yield_content` to get the contents set for this block.

```ruby
content_for :page_title, 'Hello world!'

puts yield_content :page_title # outputs: Hello world!
```

You can leverage content blocks to set the page title from a page's Frontmatter, for example.
In your main layout, you can use `yield_content` if the page title is set.

```haml
%html
  %head
   %title
     = content_for?(:page_title) ? yield_content(:page_title) : 'Welcome'
  %body
    = yield
```

Then, in `views/layouts/blog_post.haml`, you can define the content block with `content_for`

```haml
- content_for :page_title, current_page.data.title # current_page.data.title is the `title` property in your page's Frontmatter
= wrap_layout 'main.haml' do
  %article.content
    = yield
```

And finally, in your `source/posts/my-first-post.html.md`, you would set the `title` property in your page's Frontmatter.

```md
---
title: This is the title of my page!
---
# Hello world
```

This combined will result in the following HMTL:

```html
<html>
  <head>
    <title>This is the title of my page!</title>
  </head>
  <body>
    <article class="content">
      <h1>Hello world</h1>
    </article>
  </body>
</html>
```