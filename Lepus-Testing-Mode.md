# Lepus Testing Mode

Lepus provides a testing mode that allows you to test message publishing without actually sending messages to RabbitMQ.

## Basic Usage

```ruby
require 'lepus/testing'

# Enable fake publishing mode
Lepus::Testing.fake_publisher!

# Your producers will now store messages in fake exchanges instead of sending to RabbitMQ
MyProducer.publish(message)

# Check published messages
assert_equal 1, Lepus::Testing::Exchange['my_exchange'].messages.size
assert_equal 1, MyProducer.messages.size

# Clear messages
Lepus::Testing.clear_all_messages!
Lepus::Testing::Exchange['my_exchange'].clear_messages

# Disable testing mode
Lepus::Testing.disable!
```

## RSpec Matchers

Lepus provides RSpec matchers for testing message publishing:

```ruby
# Basic usage
expect { MyProducer.publish(message) }.to publish_lepus_message

# Specific number of messages
expect {
  MyProducer.publish("message 1")
  MyProducer.publish("message 2")
}.to publish_lepus_message(2)

# Specific exchange
expect { MyProducer.publish(message) }.to publish_lepus_message.to_exchange("my_exchange")

# Specific routing key
expect { MyProducer.publish(message, routing_key: "user.created") }
  .to publish_lepus_message.with_routing_key("user.created")

# Specific payload
expect { MyProducer.publish({ user_id: 123 }) }
  .to publish_lepus_message.with(a_hash_including(user_id: 123))

# Combined expectations
expect { MyProducer.publish({ user_id: 123 }, routing_key: "user.created") }
  .to publish_lepus_message
    .to_exchange("my_exchange")
    .with_routing_key("user.created")
    .with(a_hash_including(user_id: 123))

# Negative expectations
expect {
  # Do nothing
}.not_to publish_lepus_message
```

## API Reference

### Lepus::Testing

#### Methods

- `fake_publisher!` - Enable fake publishing mode
- `disable!` - Disable fake publishing mode
- `fake_publisher_enabled?` - Check if fake publishing is enabled
- `clear_all_messages!` - Clear all messages from all exchanges
- `exchanges` - Get all fake exchanges
- `exchange(name)` - Get a specific fake exchange by name
- `producer_messages(producer_class)` - Get messages for a specific producer

### Lepus::Testing::Exchange

#### Methods

- `add_message(message)` - Add a message to the exchange
- `clear_messages` - Clear all messages from this exchange
- `size` - Get the number of messages in this exchange
- `empty?` - Check if the exchange has any messages
- `find_messages(criteria)` - Find messages matching specific criteria
- `messages` - Get all messages in this exchange

#### Class Methods

- `Exchange[name]` - Get or create an exchange by name
- `Exchange.all` - Get all exchanges
- `Exchange.clear_all_messages!` - Clear all messages from all exchanges
- `Exchange.clear_all!` - Clear all exchanges (remove them completely)
- `Exchange.total_messages` - Get total number of messages across all exchanges

### Message Structure

Messages stored in fake exchanges have the following structure:

```ruby
{
  exchange: "exchange_name",
  payload: "message_content", # Original message (string or hash)
  routing_key: "routing.key",
  headers: { "key" => "value" },
  persistent: true,
  mandatory: nil,
  immediate: nil,
  content_type: "application/json",
  timestamp: Time.now
}
```

## Setup for RSpec

Add this to your `spec_helper.rb`:

```ruby
require 'lepus/testing'

RSpec.configure do |config|
  config.before(:each) do
    Lepus::Testing.fake_publisher!
    Lepus::Testing.clear_all_messages!
    Lepus::Producers.enable!
  end

  config.after(:each) do
    Lepus::Testing.disable!
  end
end
```

## Setup for Minitest

Add this to your test helper:

```ruby
require 'lepus/testing'

class ActiveSupport::TestCase
  setup do
    Lepus::Testing.fake_publisher!
    Lepus::Testing.clear_all_messages!
    Lepus::Producers.enable!
  end

  teardown do
    Lepus::Testing.disable!
  end
end
```

## Examples

See `examples/testing_example.rb` for a complete working example.

## Notes

- The testing module is **optional** and must be explicitly required with `require 'lepus/testing'`
- Fake publishing mode only works when explicitly enabled
- Messages are stored in memory and will be lost when the process exits
- When the testing module is required, it automatically overrides the Publisher methods using method aliasing
- Producers must be enabled using `Lepus::Producers.enable!` for messages to be published
