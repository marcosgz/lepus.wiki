Middlewares wrap consumer execution, allowing cross-cutting concerns such as logging, parsing, error routing, and monitoring.

## Usage

```ruby
class MyConsumer < Lepus::Consumer
  configure(queue: "q", exchange: "ex")

  use :exception_logger
  use :max_retry, retries: 6, error_queue: "q.error"
  use :json, symbolize_keys: true, on_error: proc { :reject }

  def perform(message)
    ack!
  end
end
```

Order is inside-out: the last `use` runs first.

## Built-in Middlewares

- `:exception_logger`
  - Logs the exception message to `Lepus.logger` and re-raises.
  - Options: `logger:` custom logger (default `Lepus.logger`).

- `:json`
  - Parses payload as JSON and mutates the message payload.
  - Options: `symbolize_keys:` (default false), `on_error:` (default `proc { :reject }`).

- `:honeybadger`
  - Notifies Honeybadger on exceptions and re-raises.
  - Options: `class_name:` string used in Honeybadger context.

- `:max_retry`
  - If RabbitMQ `x-death` headers indicate rejected retry count exceeded, publishes the message to `error_queue` via the default exchange and acks it; otherwise passes through.
  - Options: `retries:` Integer, `error_queue:` String.

## Custom Middleware

```ruby
class MyMiddleware < Lepus::Middleware
  def initialize(**options)
    @options = options
  end

  def call(message, app)
    # before
    app.call(message)
    # after
  end
end

class MyConsumer < Lepus::Consumer
  use MyMiddleware, bucket: "metrics"
end
```
