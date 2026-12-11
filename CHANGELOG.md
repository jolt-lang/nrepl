# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.6] - 2026-11-19

Request values reach the ops as UTF-8 text, so lookup, completions and the cider ops work with non-ASCII symbols (#26).

## [0.4.5] - 2026-11-14

Exclude clojure.core/send from nrepl.transport, so loading it no longer warns.

## [0.4.4] - 2026-11-09

### Added

- A session eval or load-file that names a namespace that doesn't exist now answers `error` / `namespace-not-found` with that ns and runs nothing, as JVM nREPL does, instead of evaluating in the worker's `*ns*`.

### Changed

- An eval that names its ns runs there but leaves the session's ns where it was. A session whose ns was removed starts its next eval in `user`.
- The README explains why editors should connect to `jolt nrepl-server` instead of jacking in, with a Calva connect sequence that starts it.

## [0.4.3] - 2026-11-04

### Added

- The `stdin` op. A session's `*in*` now reads from input the client sends, and an eval that reads with nothing pending sends `need-input` once and waits, as JVM nREPL does. An empty `stdin` marks end of input, and `interrupt` ends a waiting read. Before this, an eval that read `*in*` read the server process's own stdin.
- `lookup` sends a var's `file`, `line` and `column`, so clients that ask `lookup` before `info` get jump-to-definition. A classpath-relative `file` is resolved to its URL.
- `completions` completes through an alias or a namespace name (`str/jo`, `clojure.string/jo`), and an unscoped prefix also offers the namespace's aliases and loaded namespace names.

## [0.4.2] - 2026-11-02

### Changed

- A `load-file` op passes its `file-path` to `evaluate` as `:file`, so a def records the file and `*file*` is the path while it loads, as in JVM nREPL. A jolt whose `evaluate` predates `:file` ignores the key.

## [0.4.1] - 2026-11-02

### Changed

- A `load-file` op is evaluated as a load, so the file's `ns` form no longer switches the session's namespace, as in JVM nREPL. This uses `:load` from jolt 0.8.24, and an older jolt ignores the key.

## [0.4.0] - 2026-10-17

Eval output now streams to the client as it is flushed, one `out` or `err` message per chunk, instead of arriving all at once when the eval finishes. Output printed to `*err*` reaches the client rather than the server terminal.

Needs jolt 0.8.13 or later; `:jolt/min-version` is raised from 0.8.0 accordingly.

## [0.3.0] - 2026-10-12

Eval errors now reach the client in JVM nREPL's shape: `err` in clojure.main/err->msg form, `ex`/`root-ex` as class names with eval-error, and done on its own message. Output printed while realizing a lazy result reaches the client too.

The new shape needs a jolt with jolt-lang/jolt#1323. On older jolt (0.8.21) the previous message-only errors are kept.

## [0.2.1] - 2026-09-14

### Fixed

- `wrap-caught` now puts the resolved caught hook on the request as `caught-fn` before calling the inner handler, so middleware inside it (the wrap-rephrase pattern) sees a callable. `caught-fn` and `print?` also ride responses when the request set neither, and the config keys are stripped from responses so a fn can't leak onto the wire (#6).

## [0.2.0] - 2026-09-14

Adds an interactive error hook middleware, `nrepl.middleware.caught` (in `default-middleware`, outermost) — a port of upstream's `wrap-caught`, like `clojure.main/repl`'s `:caught` option. When an eval fails, the error goes to the hook before the eval-error response goes on the wire; whatever the hook prints is sent to the client as out/err responses. The hook is chosen per request by fully-qualified var symbol (`nrepl.middleware.caught/caught`\n"my.ns/repl-caught"), which is what libraries like rephrase plug into.

Also adds `nrepl.middleware/set-descriptor!` (required at load by ported libraries such as wrap-rephrase), untracks the generated .lsp cache, and cleans up an unused binding in interruptible-eval.

The hook fires for evals that name a session. A sessionless eval's error still reaches the client (err + eval-error), but no hook runs for it.

## [0.1.2] - 2026-09-07

The client transport's recv is interruptible: it waits for readability in 250 ms slices and checks Thread/interrupted between them, throwing InterruptedException, so a caller cancelling a read gets its thread back within a slice. The receive timeout remains the bound on the read.

## [0.1.1] - 2026-09-01

### Added

- The EPL-2.0 licence.
- Client reads take an optional deadline: `connect` accepts `:recv-timeout-secs`, and a read that returns without data counts as a closed connection.

### Changed

- `jolt.ffi/write` calls pass the value before the offset, following jolt 0.8.0. `deps.edn` declares `:jolt/min-version "0.8.0"`, since the two argument orders can't be told apart at runtime.

### Fixed

- A client's tests run on a fresh var stack, so results are filed under the var actually under test even when the client is itself inside a `deftest`.

## [0.1.0] - 2026-08-01

The cider-nrepl op set, so CIDER and Calva work against a jolt nREPL server instead of warning that the `info` op is missing.

Adds `info`, `eldoc`, `classify-symbols`, `complete` / `complete-doc` / `complete-flush-caches`, `ns-list` / `ns-vars` / `ns-vars-with-meta` / `ns-path` / `ns-aliases` / `ns-load-all`, `classpath`, `macroexpand`, `apropos`, `undef` / `undef-all`, `test` / `test-var-query` / `test-all` / `retest` / `test-stacktrace`, `analyze-last-stacktrace` / `stacktrace`, `out-subscribe` / `out-unsubscribe`, and `clojuredocs-lookup` / `clojuredocs-refresh-cache`.

The ops answer from [orchard](https://github.com/clojure-emacs/orchard) and [compliment](https://github.com/alexander-yakushev/compliment), which run on jolt as published — the same libraries cider-nrepl uses, so an editor gets data it already knows how to read. They resolve from Maven along with spec.alpha.

Use it by adding the dependency and listing both bundles:

```clojure
{:deps {jolt-lang/nrepl {:git/url "https://github.com/jolt-lang/nrepl"
                         :git/tag "v0.1.0" :git/sha "5314b3d97ea3"}}
 :nrepl/middleware [nrepl.middleware/default-middleware
                    cider.nrepl/cider-middleware]}
```

Needs jolt 0.5.14 for three of them: `describe` advertising a cider-nrepl version, `out-subscribe` not echoing an eval's own output twice, and the frames in `analyze-last-stacktrace`. On 0.5.13 the rest work and those three degrade; the suite probes for the seams and reports which tier it ran at.

## [0.0.1] - 2026-06-22

First tagged release. Reference as a jolt git dependency via deps.edn with :git/url and this commit's SHA.
