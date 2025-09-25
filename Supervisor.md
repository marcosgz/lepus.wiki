The supervisor coordinates consumer worker processes: booting, monitoring, replacing crashed workers, and terminating gracefully.

## Responsibilities
- Discover non-abstract `Lepus::Consumer` classes and group them by configured worker name
- Fork a worker process per group and start it
- Monitor child processes, replace terminated ones, and react to shutdown signals
- Maintain a pidfile and forward termination signals to children

## Boot

By default, the supervisor attempts to require Rails and `config/environment`. Use `--require-file` to customize.

On boot it:
- Starts the process registry
- Eager-loads consumers and validates configuration
- Verifies RabbitMQ connectivity
- Sets up logging and procline

## Lifecycle and Signals

- Graceful termination sends `TERM` to children and waits up to `shutdown_timeout` seconds before forcing `QUIT`.
- Immediate termination sends `QUIT` to children.
- Child processes can signal the supervisor to initiate shutdown when encountering boot-time fatal errors.

## Pidfile

- Default pidfile: `tmp/pids/lepus.pid` (override with `--pidfile`).

## Procline

- Shows supervising PIDs and summary: `supervisor: supervising <pid1, pid2, ...>`.

## Options

- `require_file`: file to require before consumer discovery
- `pidfile`: path to pidfile
- `shutdown_timeout`: max seconds to wait for graceful child termination
- `consumers`: optional list of class names to run (subset)

The CLI (`lepus`) starts the supervisor with these options.
