Frontman supports vairous templating languages out of the box. You can even use multiple templating languages in a single file.

### ERB
[Docs](http://www.kuwata-lab.com/erubis/users-guide.html) | [Erubis Gem](https://rubygems.org/gems/erubis/versions/2.7.0)

Embedded Ruby (ERB) allows you to use Ruby within your HTML. Frontman executes your Ruby code in any file with the `.erb` extension.

### Markdown
[Docs](https://kramdown.gettalong.org/documentation.html) | [Kramdown Gem](https://rubygems.org/gems/kramdown)

Markdown is an abstraction on top of HTML, which allows for a simplified syntax to create simple HTML documents. Frontman converts your markdown to HTML for any file with the `.md` extension.

### HAML
[Docs](http://haml.info/docs.html) | [HAML Gem](https://rubygems.org/gems/haml)

HTML abstraction markup language (HAML) is an abstraction on top of HTML, which also allows you to execute Ruby code. Frontman converts HAML to HTML and executes Ruby code in any file with the `.haml` extension.

### Adding a new templating language
To add a new templating language to Frontman, you need to update the [`Frontman::RendererResolver#get_renderer`](https://github.com/algolia/frontman/blob/master/lib/frontman/renderers/renderer_resolver.rb), like this:

```ruby
require 'frontman/renderers/erb_renderer'
require 'frontman/renderers/haml_renderer'
require 'frontman/renderers/markdown_renderer'

module Frontman
  class RendererResolver
    def get_renderer(extension)
      renderers = {
        'erb': Frontman::ErbRenderer.instance,
        'md': Frontman::MarkdownRenderer.instance,
        'haml': Frontman::HamlRenderer.instance,
        'your-extension': CustomRenderer.instance
      }

      renderers[extension.to_sym]
    end
  end
end
```

Your custom renderer must extend the [`Frontman::Renderer`](https://github.com/algolia/frontman/blob/master/lib/frontman/renderers/renderer.rb) class, and implement the methods defined in there.