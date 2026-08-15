# datalevin-server

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

**HTTP Datalog store server for [tln](https://github.com/opentalon/tln-language) — the JVM/Clojure sidecar behind the [tln-datalevin](https://github.com/opentalon/tln-datalevin) store plugin.**

A small [Datalevin](https://github.com/juji-io/datalevin)-backed server exposing the query/transact/schema/health HTTP endpoints the tln-datalevin client speaks. It was extracted from the tln-language repo (a Go project shouldn't ship a Clojure sidecar).

## Run

```bash
clojure -M:run          # listens on http://localhost:8898
```

## How it fits

tln core is store-agnostic (ships only an in-memory store). Datalevin is a **store plugin**: [`tln-datalevin`](https://github.com/opentalon/tln-datalevin) is the HTTP client, selected via `mod.tln` + `config/store.tln`; **this repo is the server** it connects to. See [ADR 0013](https://github.com/opentalon/tln-language/blob/master/docs/design/0013-mod-tln-plugin-loading.md).

## License

Apache 2.0 — see [LICENSE](LICENSE).
