# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.0 (2026-12-08)

First release.

- `Level` (`Error` to `Trace`) and records with a target, a message,
  typed key-value fields (`kv`, `Value`, `ToValue`) and a timestamp.
- `Logger` with sinks and a filter, shared by child loggers that add a
  target (`target`) and fixed fields (`with`); `lazy` for messages that
  cost to build.
- `Filter`: `warn,http=debug,db::pool=trace` directives, longest target
  wins; errors say what to write, with a near-miss hint.
- Sinks: `TextSink` (colored on a terminal unless `NO_COLOR`),
  `JsonSink` (JSON lines), both over any `Write`; `MemorySink` for tests;
  the `Sink` trait for your own.
- The installed logger: `init` (text to stderr, filter from `NABI_LOG`),
  `init_from_env`, `init_json`, `set_logger`, `reset`, and `error` ..
  `trace`, `log`, `lazy`, `enabled`, `flush`. A filtered-out call costs
  one atomic load.
- Pure Nabi, every target including wasm. Needs Nabi 0.1.13 or later.
