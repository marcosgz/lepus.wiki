Consumers receive messages from queues and process them through a middleware pipeline before invoking your `perform` method.

## Define a Consumer

```ruby
class MyConsumer < Lepus::Consumer
  configure(
    queue:    "queue_name",
    exchange: "exchange_name",
    routing_key: %w[routing_key1 routing_key2],
  )

  use :exception_logger
  use :max_retry, retries: 6, error_queue: "queue_name.error"
  use :json, symbolize_keys: true

  def perform(message)
    # message.delivery_info
    # message.metadata
    # message.payload (e.g., parsed JSON)
    ack!
  end
end
```

- Return one of: `ack!`, `reject!`, `requeue!`, `nack!`.

## Configuration Options

- `queue`: String or `{ name:, durable:, arguments: ... }` (required)
- `exchange`: String or `{ name:, type:, durable:, ... }` (required)
- `routing_key`: String or `Array<String>`
- `bind`: `{ routing_key:, arguments: { ... } }`
- `retry_queue`: `true` or `{ name:, durable:, delay:, arguments: ... }`
- `error_queue`: `true` or `{ name:, durable:, ... }`
- `channel`: `{ pool_size:, abort_on_exception:, shutdown_timeout: }`
- `prefetch`: Integer (default 1)
- `worker`: `{ name:, threads: }` to assign consumer to a worker and set its thread count

When `retry_queue` is set, the main queue is configured with DLX arguments and messages sent to the retry queue wait `delay` ms before being redelivered. Pair with the `MaxRetry` middleware to route permanently failing messages to `error_queue`.

## Middleware

Built-ins:
- `:exception_logger` — logs errors to `Lepus.logger` and re-raises
- `:json` — parses JSON payload; supports `symbolize_keys` and `on_error`
- `:honeybadger` — reports exceptions using Honeybadger
- `:max_retry` — acks and forwards to `error_queue` after exceeding retry counts

Custom middleware:

```ruby
class MyMiddleware < Lepus::Middleware
  def call(message, app)
    app.call(message)
  end
end

class MyConsumer < Lepus::Consumer
  use MyMiddleware
end
```

## Publishing from a Consumer

Use the consumer’s exchange by default or override the target exchange:

```ruby
class MyConsumer < Lepus::Consumer
  configure(queue: "q", exchange: "ex")

  def perform(message)
    # To the same exchange
    publish_message({ ok: true }, routing_key: "events.ok")

    # To a different exchange
    publish_message({ audit: true }, exchange_name: "audit")

    ack!
  end
end
```

If running inside the handler, publishing reuses the current channel when possible for efficiency.

## Testing Consumers

```ruby
require "lepus/testing"
Lepus::Testing.enable!

result = Lepus::Testing.consumer_perform(MyConsumer, { payload: { name: "Jane" } })
# => :ack | :reject | :requeue | :nack

Lepus::Testing.disable!
```

When testing is enabled, unhandled exceptions in `perform` are re-raised so your test suite can fail explicitly.
