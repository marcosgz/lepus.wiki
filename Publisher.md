### Publisher

`Lepus::Publisher` provides a low-level API to publish messages to a RabbitMQ exchange using the configured producer connection pool.

#### Initialize

```ruby
publisher = Lepus::Publisher.new("my_exchange", type: :topic, durable: true)
```

- Defaults: `{ type: :topic, durable: true, auto_delete: false }`.

#### Publish

```ruby
# Connection and channel are managed for you
publisher.publish("Hello")
publisher.publish({ user_id: 123, action: "login" }, routing_key: "user.login")

# Using an existing channel (advanced)
Lepus.config.producer_config.with_connection do |conn|
  conn.with_channel do |channel|
    publisher.channel_publish(channel, { id: 1 }, routing_key: "events.created")
  end
end
```

- Strings use `content_type: "text/plain"`.
- Non-strings are JSON-encoded with `content_type: "application/json"`.
- Additional publish options: `routing_key`, `headers`, `persistent`, `mandatory`, `immediate`, etc.

#### Producer Connection Pool

Configure the dedicated pool used by publishers:

```ruby
Lepus.configure do |config|
  config.producer(pool_size: 2, pool_timeout: 10.0)
end
```

#### Testing Mode

When `lepus/testing` is required:

```ruby
Lepus::Testing.enable!

publisher.publish({ id: 1 }) # Stored in-memory instead of RabbitMQ

Lepus::Testing.exchange("my_exchange").messages # => array of hashes
Lepus::Testing.clear_all_messages!
Lepus::Testing.disable!
```

#### Related

- See `Producers` for a higher-level API around `Publisher`.
