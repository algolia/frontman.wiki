By default, Frontman does not handle the generation of your assets. You can add any external assets pipeline (like Webpack, Parcel) to Frontman so that we run the pipeline during builds or while you're developing.

You can add asset pipelines directly from your `config.rb` file.

**Asset pipelines are run in parallel while in** `:serve` **mode, and syncronous while in** `:build` **mode.**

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

The `timing` parameter can either be `:before` or `:after`, and will indicate when Frontman has to run your command. 

The `mode` parameter can be either `:build`, `:serve`, or `:all`. This parameter tells Frontman in which mode it should execute this command.

The `delay` parameter indicates how long Frontman should wait (in seconds) before running the next command. This can be useful if you want to wait for the output of your command.


