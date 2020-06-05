By default, Frontman doesn't handle the generation of your assets (e.g., images, CSS, JavaScript). You can add an external assets pipeline (using Webpack, Parcel, etc.) to Frontman for it to run the pipeline when developing or building.

You can add asset pipelines directly from your `config.rb` file.

```ruby
add_asset_pipeline(
  name: 'Webpack server',
  command: 'yarn run start',
  timing: :before,
  mode: :serve,
  delay: 4,
)

add_asset_pipeline(
  name: 'Webpack build',
  command: 'yarn run build',
  timing: :before,
  mode: :build
)
```

Asset pipelines are run in parallel in `:serve` mode, and synchronously in `:build` mode.

- The `timing` parameter can either be `:before` or `:after`, and indicates when Frontman runs your command (before or after compiling the site). 
- The `mode` parameter can be either `:build`, `:serve`, or `:all`. It tells Frontman in which mode it should execute this command.
- The `delay` parameter indicates how long Frontman should wait (in seconds) before running the next command. This can be useful when you want to wait for the output of your command.
