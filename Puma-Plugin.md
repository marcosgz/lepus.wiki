A Puma plugin is available to run the Lepus supervisor alongside Puma and have Puma manage its lifecycle.

**Note: This plugin is experimental and may change in future versions.**


## Setup

In your `puma.rb`:

```ruby
plugin :lepus
```

- Requires Puma 6.x+
- Puma will start the Lepus supervisor and monitor it
