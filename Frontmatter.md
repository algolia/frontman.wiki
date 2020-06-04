You can make use of YAML Frontmatter in your ERB files to set page-specific variables, such as title and description.
You **must** place your YAML Frontmatter at the top of your page in the following format:
```erb
---
title: "Hello world!"
layout: "custom.haml"
languages:
  - English
  - French
---

I speak the following languages: 
<% current_page.data.languages.each do |lang| %>
* <%= lang %>
<% end %>

```