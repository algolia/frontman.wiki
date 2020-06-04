You can dynamically create pages by adding a proxy. Dynamic pages are useful when you have a lot of data, and you don't want to create a lot of different files to maintain these pages.

You can create a proxy right in your `config.rb`, using the `add_proxy` method. This method takes three parameters:
* `destination` - Required. The URL on which you want your page to be available. You **must** include the `/index.html` at the end; Frontman will make the page available like the other pages.
* `template` - Required. The template we render on this URL, relative from your templates directory (`views/layouts/`, unless specified otherwise).
* `data` - Optional. Any data that you want to make available to the template.

```ruby
sitemap_tree.add_proxy('/your-target-url/index.html', 'your-template.haml', { page_title: 'Hello world' })
```

For example, let's assume you have a list of employees, and you want to generate a page for each of them. You can loop over your list, and pass the employee name to your template:

```ruby
['Jane', 'Joe'].each do |employee|
  sitemap_tree.add_proxy("/about/#{employee}/index.html", 'about.haml', { employee_name: employee })
end
```

In your `about.haml` layout, you then have access to the `employee_name` variable.

```haml
%h1
 = "This is the about page of #{employee_name}"
```