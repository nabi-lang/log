<img src="https://raw.githubusercontent.com/nabi-lang/nabi/main/assets/icons/icon-512-transparent.png" alt="Nabi" width="96">

# log

[![CI](https://github.com/nabi-lang/log/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/log/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/log?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/log) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

Leveled, structured logging for Nabi. A record has a level, a target
(the part of the program it comes from, `db::pool`), a message and
typed key-value fields. A `Logger` filters records and hands them to
its sinks: text lines for people, JSON lines for machines, any `Write`,
memory for tests, or a `Sink` of your own. Child loggers add a target
and fixed fields; a filter such as `warn,http=debug,db::pool=trace`
picks the level per target, from `NABI_LOG` or from code.

## Add it

```sh
nabi add log
```

Needs Nabi 0.1.13 or later.

## Usage

```nabi
log::init();                                     // text to stderr, NABI_LOG or `info`
log::info("listening", [log::kv("port", 8080)]);

let db = log::logger().target("db").with("conn", 3);
db.debug("query", [log::kv("ms", 12)]);          // shown with NABI_LOG=info,db=debug
```

```text
2026-12-08T13:45:01.123Z INFO  listening port=8080
2026-12-08T13:45:01.125Z DEBUG db: query conn=3 ms=12
```

The filter is comma-separated directives: a level sets the default,
`target=level` a target and those under it (`db` covers `db::pool`, not
`dbx`), the longest match wins, and `off` silences. A directive it cannot
read is skipped with a warning that says what to write:

```text
log: NABI_LOG: `inof` is not a level; write one of off, error, warn, info, debug, trace (did you mean `info`?), or `target=level` (`db=debug`)
```

Build a logger of your own for other sinks or a fixed filter, and
install it with `set_logger`, or keep it as a value:

```nabi
let mem = log::MemorySink::new();
let l = log::Logger::new()
    .sink(log::JsonSink::stderr())
    .sink(mem)
    .filter(try! log::Filter::parse("info,http=debug"));
l.target("http").debug("request", [log::kv("path", "/"), log::kv("ok", true)]);
assert(mem.lines() == ["DEBUG http: request path=/ ok=true"]);
```

A call below the filter's most verbose level returns after one atomic
load; `log::enabled` and `log::lazy` skip the work of building a
message nobody reads. Records are written as they come, under the
logger's lock, so lines from several threads never interleave.

## Docs

https://docs.nabi-lang.org/packages/log/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
