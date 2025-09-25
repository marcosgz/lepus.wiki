# CLI

The `lepus` CLI starts the supervisor and worker processes to run your consumers.

## Start

```bash
bundle exec lepus
# or select specific consumers
bundle exec lepus start MyConsumer1 MyConsumer2 --debug
# comma separated also works
bundle exec lepus start MyConsumer1,MyConsumer2
```

Options:
- `--debug` — set logger level to DEBUG
- `--logfile PATH` — log to file instead of STDOUT
- `--pidfile PATH` — set supervisor pidfile path
- `-r, --require-file PATH` — require a file before boot (e.g., Rails env)

Examples:

```bash
# Require Rails before booting
bundle exec lepus -r config/environment.rb

# Log to file and set a custom pidfile
bundle exec lepus --logfile log/lepus.log --pidfile tmp/pids/lepus.pid
```

If you pass consumer names, only those will be run; otherwise all discovered, non-abstract consumers are started.
