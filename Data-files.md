Data files allow you to store data in YAML files, and reuse it across your project.

## Registering data files

You can register directories containing data files directly from your `config.rb` file:

```ruby
register_data_dirs(['app_data'])
```

This registers all YAML files in the `app_data/` directory, and makes them available via a method in your pages and layouts. This method is the name of the directory, in this case, `app_data`. The files in this directory are the methods that hold the data. This method of accessing data also works for sub-directories.

**You can't use a directory called `data/`, this is a reserved name in Frontman.**

## Examples

Consider the following directory structure:

```
app_data/
├── people.yml
└── departments/
    ├── sales.yml
    └── engineering.yml
```

After you register your `app_data/` directory, you can access all its data via the `app_data` method. Let's assume your `people.yml` file has the following content:

```yml
- Idris
- Viola
- Naomi
```

Now, in any of your templates, you can access these names:

```erb
<% app_data.people.each do |name| %>
  <%= name %>
<% end %>
```

This approach also works with sub-directories. For example, let's assume your `departments/sales.yml` file has the following content:

```yml
enterprise:
  - Idris
mid-market:
  - Viola
```

You can list all departments and employees by accessing the data in the following way:

```erb
<% app_data.departments.sales.each do |segment, employees| %>
People working in the <%= segment %> segment: <%= employees.join(', ') %>.
<% end %>
```