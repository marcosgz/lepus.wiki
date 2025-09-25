# Producers

Lepus producers are lightweight classes that encapsulate exchange configuration and default publish options. They provide a clean API to publish messages using class or instance methods, and integrate with producer hooks for enabling/disabling publishing.

## Define a Producer

```ruby
class UserEventsProducer < Lepus::Producer
  configure(exchange: "user_events")
end

class OrderEventsProducer < Lepus::Producer
  configure(
    exchange: { name: "order_events", type: :direct, durable: true },
    publish:  { persistent: true, mandatory: false }
  )
end

class NotificationProducer < Lepus::Producer
  configure(exchange: "notifications") do |definition|
    definition.publish_options[:persistent] = true
  end
end
```

- `exchange`: String or Hash. Hash keys mirror Bunny exchange options. Defaults are `type: :topic, durable: true, auto_delete: false`.
- `publish`: Hash. Default publish options merged with each call.

## Publish Messages

```ruby
# Class methods
UserEventsProducer.publish("User created: 123")
OrderEventsProducer.publish({ order_id: 456, status: "created" }, routing_key: "order.created")

# Instance methods
producer = NotificationProducer.new
producer.publish({ message: "Welcome!", user_id: 789 }, routing_key: "user.welcome")
```

- Strings are sent with `content_type: "text/plain"`.
- Non-strings are JSON-encoded with `content_type: "application/json"`.

## Producer API

- `configure(opts = {}, &block)`
  - `exchange`: String or `{ name:, type:, durable:, auto_delete:, ... }`
  - `publish`: `{ persistent:, mandatory:, immediate:, headers:, ... }`
- `publish(message, **options)`
  - Merges `definition.publish_options` plus provided `options`.
- `publisher`
  - Returns a `Lepus::Publisher` configured with the producer’s exchange.
- `definition`
  - Returns `Lepus::Producers::Definition` with `exchange_name`, `exchange_options`, `publish_options`.

## Producer Hooks (enable/disable publishing)

Use hooks to disable/enable publishing globally, per producer, or by exchange.

```ruby
# Globally
Lepus::Producers.disable!
Lepus::Producers.enable!

# Specific producers
Lepus::Producers.disable!(UserEventsProducer, OrderEventsProducer)
Lepus::Producers.enable!(UserEventsProducer)

# By exchange
Lepus::Producers.disable!("user_events", "order_events")
Lepus::Producers.enable!("notifications")

# Block-scoped
Lepus::Producers.without_publishing do
  UserEventsProducer.publish("skipped")
end

Lepus::Producers.without_publishing(UserEventsProducer) do
  UserEventsProducer.publish("skipped")
  OrderEventsProducer.publish("sent")
end

Lepus::Producers.disable!
Lepus::Producers.with_publishing do
  UserEventsProducer.publish("sent")
end
```

- `Lepus::Producers.enabled?(ProducerClass)` / `disabled?(ProducerClass)`
- `Lepus::Producers.exchange_enabled?("exchange_name")`

## Configuration for Producer Connections

Configure a dedicated connection pool for publishers:

```ruby
Lepus.configure do |config|
  config.producer do |c|
    c.pool_size = 1
    c.pool_timeout = 5.0
  end
  # Or inline
  # config.producer(pool_size: 1, pool_timeout: 5.0)
end
```

Note: The producer `pool_size` controls the number of Bunny connections (`Bunny::Session`). Bunny provides efficient channel pooling on top of a single connection, so a pool size of 1 is sufficient for most applications.


## Testing Producers

Enable test mode to capture messages in-memory:

```ruby
require "lepus/testing"
Lepus::Testing.enable!

UserEventsProducer.publish({ id: 1 })

# Inspect published messages per producer
UserEventsProducer.messages # => array of hashes

# Or per exchange
Lepus::Testing.exchange("user_events").messages

Lepus::Testing.clear_all_messages!
Lepus::Testing.disable!
```

See also: `Publisher` for lower-level publishing.
