# Workers & Concurrency

Workers are process-level units that host one or more consumer classes and manage their concurrent subscriptions. Each worker process can spawn multiple threads per consumer and uses a shared connection pool.


 Assign Consumers to Workers

```ruby
Lepus.configure do |config|
  # Default worker
  config.worker(:default) do |w|
    w.pool_size = 1
    w.pool_timeout = 5.0
    w.before_fork { ActiveRecord::Base.clear_all_connections! }
    w.after_fork  { ActiveRecord::Base.establish_connection }
  end

  # Another worker definition by name
  config.worker(:datasync, pool_size: 1, pool_timeout: 5.0)
end

class ImportConsumer < Lepus::Consumer
  configure(queue: "import", exchange: "import", worker: { name: :datasync, threads: 3 })
end
```

- Worker config (process-level): `pool_size`, `pool_timeout`, `before_fork`, `after_fork`.
- Consumer config (class-level): `worker: { name:, threads: }` assigns the consumer to a named worker and sets thread count.


 Subscription Model

For each consumer class, a worker creates `threads` subscriptions:
- Creates a channel per subscription with optional prefetch.
- Declares exchange and queues (main, retry, error as configured).
- Binds queues using provided routing keys and arguments.
- Subscribes using a `Lepus::Consumers::Handler` which invokes middlewares and `perform`.

 Connection Pooling

- Each worker has its own `Lepus::ConnectionPool` sized by worker's `pool_size`.
- The pool size refers to **Bunny connections** (`Bunny::Session`), not channels.
- Bunny has powerful built-in channel pooling, so a single connection is sufficient in most cases.
- Each consumer subscription gets a dedicated channel from the worker's connection pool.
- Channels are created via the pool (`with_connection { |bunny| bunny.create_channel(...) }`).
- Publisher connections use a separate dedicated producer pool.

 Error Handling in Threads

- Channel threads register `on_uncaught_exception` to delegate errors to `config.on_thread_error` (Rails Railtie sets this by default).
- Unhandled errors during setup trigger a clean shutdown of the worker process so the supervisor can restart it.

 Graceful Shutdown

- On shutdown, active subscriptions are cancelled and the worker’s connection pool is closed.

 Procline and Metadata

- Worker procline: `worker-<name>: <num_consumers> consumers`.
- Metadata includes worker name and consumer class names for logging/visibility.
