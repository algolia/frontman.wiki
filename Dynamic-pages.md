You can dynamically create pages by adding a proxy. Dynamic pages are useful when you have a lot of data and you don't want to manually create different files for it.

You can create a proxy in your `config.rb` file, using the `add_proxy` method. This method takes three parameters:

* `destination` (required) — The URL on which you want your page to be available. You must include `/index.html` at the end. Frontman makes the page available like any other page.
* `layout` (required) — The layout to wrap the page with.
* `data` (optional) — Any data you want to provide.

```ruby
sitemap_tree.add_proxy('/target/url/index.html', 'views/layouts/custom_layout.haml', { page_title: 'Hello, world!' })
```

For example, let's assume you have a list of employees, and you want to generate a page for each of them. You can loop over your list, and pass the employee name to your template:

```ruby
['Idris', 'Naomi'].each do |employee|
  sitemap_tree.add_proxy("/about/#{employee.downcase}/index.html", 'views/layouts/about.haml', { employee_name: employee, title: employee })
end
```

In your `about.haml` layout, you can access the `employee_name` variable.

```haml
%h1
  = "About page of #{employee_name}"
```