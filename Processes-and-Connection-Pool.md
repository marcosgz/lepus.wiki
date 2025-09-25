Lepus runs multiple cooperating processes and threads to handle message consumption reliably.

## Process Model

- `Supervisor` (parent): forks worker processes, monitors, replaces on exit, manages signals and pidfile.
- `Worker` (child): hosts consumer subscriptions, creates channels and queues, and processes deliveries.

Both inherit from `Lepus::Processes::Base` and use `Processes::Runnable` for lifecycle and threading helpers.

## Registration & Heartbeats

Process registration/heartbeat utilities (see `lib/lepus/process_registry.rb`) maintain liveness info and are surfaced via log events.

## Signals and Shutdown

- Workers respect `TERM`/`QUIT` through `Runnable` and clean up subscriptions and pools.
- Supervisor coordinates graceful vs immediate shutdown and reaping/respawning of forks.

## Connection Pooling

- Worker processes manage a `Lepus::ConnectionPool` sized by worker configuration.
- Producer publishing uses a separate pool via `Lepus.config.producer_config`.
- Channels are created per subscription with optional `prefetch`.

## App Executor

- Async sections are wrapped in `Lepus::AppExecutor` (Rails executor when present) to ensure thread safety with Rails.

## Procline

- Each process updates its procline with role and details for observability.
