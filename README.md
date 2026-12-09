# mcp

A Model Context Protocol client for Clojure/Babashka: the protocol core, the
stdio and streamable-HTTP transports, and OAuth policy for protected servers.
It sits on [host](https://github.com/kmetia/host) and
[net](https://github.com/kmetia/net); the kmet application and its mcp-adapter
extension consume it.

## Namespaces

| Namespace | What it owns |
|---|---|
| `kmet.mcp.client` | connection lifecycle, eras and request dispatch |
| `kmet.mcp.transport` | the transport protocol and shared framing |
| `kmet.mcp.transport.stdio` | a server child process over JSON-RPC lines |
| `kmet.mcp.transport.http` | streamable HTTP and legacy SSE connections |
| `kmet.mcp.auth` | discovery, credential storage and token lifecycle |

## Install

```clojure
{:deps {kmet/host {:git/url "https://github.com/kmetia/host.git"
                   :git/sha "<full-commit-sha>"}
        kmet/net {:git/url "https://github.com/kmetia/net.git"
                  :git/sha "<full-commit-sha>"}
        kmet/mcp {:git/url "https://github.com/kmetia/mcp.git"
                  :git/sha "<full-commit-sha>"}}}
```

The `:test` alias uses the sibling `../host` and `../net` checkouts.

## Tests

    bb test
    jolt test

The JVM test classpath is `clojure -M:test`; it opens a REPL, where you can
require the test namespaces and run `clojure.test/run-tests`. There is no
separate JVM test runner equivalent to the `bb`/`jolt` tasks.

## License

Copyright © 2026 — present Marko Kocic <marko@euptera.com>

Licensed under the Eclipse Public License 2.0 ([EPL-2.0](LICENSE)).
