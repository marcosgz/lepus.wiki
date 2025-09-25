When used in a Rails app, Lepus integrates via a Railtie to set defaults and logging.

## Railtie Defaults

- `app.executor` is assigned to `Lepus.config.app_executor` for wrapping async work
- `on_thread_error` is set to report via `Rails.error.report` (Rails 7+), or logs to `Lepus.logger`
- `Lepus::LogSubscriber` attaches to `:lepus` events for structured logs

## Logging Events

The log subscriber emits events such as:
- `start_process` / `shutdown_process`
- `register_process` / `deregister_process`
- `prune_processes`
- `thread_error`
- `graceful_termination` / `immediate_termination`
- `replace_fork`

Each message includes version, timings, and process metadata (pid, hostname, process_id, name).

## Configuration in Rails

```ruby
# config/application.rb
config.lepus.app_executor = nil           # defaults to app.executor
config.lepus.on_thread_error = ->(ex) { Rails.error.report(ex, handled: false) }
```

The Railtie copies these into `Lepus.config` during initialization.
