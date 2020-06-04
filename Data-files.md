Data files allow you to store reusable data in YAML files.

## Registering data files
You can register directories containing data files directly from your `config.rb`:
```ruby
register_data_dirs(['app_data'])
```

The code above will register all YAML files in the `app_data` folder, and make them available through a method in your templates. This method is the name of the folder, in this case, `app_data`. The files in this directory are the methods that hold the data. This method of accessing data also works for subdirectories.

**Please note: you can't use** `data` **because it is a reserved name in Frontman**.

## Examples
Consider the following directory structure:
```
- app_data /
  - people.yml
  - departments/
    - sales.yml
    - engineering.yml
```

After you register your `app_data` directory, you can access all data in it through the `app_data` method. Let's assume your `people.yml` has the following content:

```yml
- Bob
- Alice
- Jane
```

Now, in any of your templates, you have access to these names:

```erb
<% app_data.people.each do |name| %>
  <%= name %>
<% end %>
```

This approach also works with subdirectories. For example, let's assume your `departments/sales.yml` file has the following contents:

```yml
enterprise:
  - Bob
mid-market:
  - Alice
```

You can list all departments and employees by simply accessing the data in the following way:
```erb
<% app_data.departments.sales.each do |segment, employees| %>
People working in the <%= segment %> segment:
  <% employees.each do |name| %>
    * <%= name %>
  <% end %>
<% end %>
```