# jolt-lang/nrepl

nREPL for [Jolt](https://github.com/jolt-lang/jolt) — the server-side middleware
that grows jolt's built-in nREPL into the full feature set, plus an nREPL client.

Jolt ships a small, extensible nREPL server in core (`jolt nrepl-server`): bencode
over a socket, with `clone` / `describe` / `eval` / `load-file` / `close`. This
library adds the rest as **middleware** — the base nREPL features, and the
cider-nrepl op set editors expect:

| Feature | op(s) | ns |
| --- | --- | --- |
| Stateful, isolated sessions | `clone` `close` `ls-sessions` `eval` | `nrepl.middleware.session` |
| Interactive error hook | — | `nrepl.middleware.caught` |
| Interruptible eval | `interrupt` | `nrepl.middleware.interruptible-eval` |
| Autocomplete | `completions` | `nrepl.middleware.completion` |
| Docs / eldoc | `lookup` | `nrepl.middleware.lookup` |
| Symbol info, docs, definition | `info` `eldoc` `classify-symbols` | `cider.nrepl.middleware.info` |
| Context-aware completion | `complete` `complete-doc` `complete-flush-caches` | `cider.nrepl.middleware.complete` |
| Namespace browser | `ns-list` `ns-vars` `ns-vars-with-meta` `ns-path` `ns-aliases` `ns-load-all` | `cider.nrepl.middleware.ns` |
| Classpath | `classpath` | `cider.nrepl.middleware.classpath` |
| Macroexpansion | `macroexpand` | `cider.nrepl.middleware.macroexpand` |
| Search | `apropos` | `cider.nrepl.middleware.apropos` |
| Undefining | `undef` `undef-all` | `cider.nrepl.middleware.undef` |
| Tests | `test-var-query` `test` `test-all` `retest` `test-stacktrace` | `cider.nrepl.middleware.test` |
| Error analysis | `analyze-last-stacktrace` `stacktrace` | `cider.nrepl.middleware.stacktrace` |
| Server output | `out-subscribe` `out-unsubscribe` | `cider.nrepl.middleware.out` |
| ClojureDocs | `clojuredocs-lookup` `clojuredocs-refresh-cache` | `cider.nrepl.middleware.clojuredocs` |

## Server: use the middleware

Add the dependency and list the middleware in your project's `deps.edn`; jolt
composes them over the built-in handler:

```clojure
{:deps {jolt-lang/nrepl {:git/url "https://github.com/jolt-lang/nrepl"
                         :git/tag "v0.4.6" :git/sha "29c92b7"}}
 :nrepl/middleware [nrepl.middleware/default-middleware
                    cider.nrepl/cider-middleware]}
```

Then:

```
jolt nrepl-server          # default port 7888; writes .nrepl-port
jolt nrepl-server 12345    # explicit port
```

Connect your editor (CIDER / Calva / Cursive) to the port in `.nrepl-port`. Your
project's deps are on the source roots and its native libs are loaded, so
`(require '[some.lib])` works in the session.

### Editors: connect, don't jack in

Start the server with `jolt nrepl-server`, then use your editor's connect command
(`cider-connect-clj`, Calva's *Connect to a running REPL in your project*, a Cursive
*Remote* run configuration).

An editor's default jack-in on a `deps.edn` project starts the JVM with `clojure`,
which can't run this library. It has the same `nrepl.*` namespaces as nrepl/nrepl
but is built on `jolt.ffi`, so the JVM stops with:

```
Could not locate jolt/ffi__init.class, jolt/ffi.clj or jolt/ffi.cljc on classpath.
```

To make Calva's Jack-in command start jolt instead, add a custom connect sequence to
`.vscode/settings.json`:

```json
{
  "calva.replConnectSequences": [
    {
      "name": "Jolt",
      "projectType": "custom",
      "customJackInCommandLine": "jolt nrepl-server",
      "nReplPortFile": [".nrepl-port"]
    }
  ]
}
```

Each session keeps its own current namespace and runs evals on a dedicated
serialized worker thread, so sessions are isolated and a long eval doesn't block
other ops. `interrupt` aborts the running eval and the session keeps serving.
An eval's output reaches the client as it is printed, one `out` (or `err`)
message per flush, not all at once when the eval finishes. That needs jolt
0.8.13, the floor `deps.edn` declares.

Leave `cider.nrepl/cider-middleware` out if you only want eval: the cider ops are
what pull in orchard and compliment.

### Interactive error hook

`nrepl.middleware.caught` (in `default-middleware`, outermost) ports upstream's
`wrap-caught`: a hook for errors that should be conveyed interactively, like
`clojure.main/repl`'s `:caught` option. When an eval fails, the error goes to
the hook before the eval-error response goes on the wire; whatever the hook
prints is sent to the client as `out`/`err` responses. This is what libraries
like [rephrase](https://github.com/seancorfield/rephrase) plug into:

```clojure
;; in the request (string keys over the wire):
{"op" "eval", "code" "(+ 1 nil)",
 "nrepl.middleware.caught/caught" "org.corfield.rephrase/repl-caught"}

;; or as server-side middleware, how wrap-rephrase does it:
(defn wrap-rephrase [h]
  (fn [msg] (-> msg (assoc :nrepl.middleware.caught/caught 'rephrase/repl-caught) (h))))
```

Middleware that assoc's the option must be listed BEFORE
`nrepl.middleware/default-middleware` in `:nrepl/middleware`, or the session
middleware never sees it (first-listed is outermost). `nrepl.middleware` also
provides `set-descriptor!`, which ported libraries (wrap-rephrase among them)
require at load.

An unresolvable `caught` symbol gets an `error` response (the eval still runs),
and `nrepl.middleware.caught/print? "true"` puts the printed message back in
the response under `"nrepl.middleware.caught/throwable"`.

Like upstream, `wrap-caught` assocs the effective hook onto the request under
`:nrepl.middleware.caught/caught-fn` before calling the next handler — a var
when resolved from `caught`, otherwise the request's fn value, otherwise the
default — so middleware further in the stack (the rest of the wrap-rephrase
pattern) sees a callable. The `caught-fn` and `print?` options may also ride
the eval-error response itself (keyword keys) when the request didn't set
them; request options win. Neither the hook nor the option keys ever reach
the wire.

The hook fires for evals that name a session — that is where the error is
attached. A sessionless eval's error still reaches the client (`err` +
`eval-error`), but no hook runs for it.

Three of the ops need jolt 0.5.14: `describe` advertises a cider-nrepl version
(CIDER checks for one), `out-subscribe` stops echoing an eval's own output back a
second time, and the frames in `analyze-last-stacktrace` are filled in. On 0.5.13
the rest still work and those three degrade.

## Client

```clojure
(require '[nrepl.core :as nrepl])

(let [t (nrepl/connect "127.0.0.1" 7888)
      s (nrepl/new-session t)]
  (nrepl/response-values (nrepl/message t {:op "eval" :code "(+ 1 2)" :session s}))  ;=> [3]
  (nrepl/close t))
```

`message` sends a message (an `:id` is added) and returns the responses for it up
to `"done"`. `combine-responses`, `response-values`, `new-session`, and the
`code` macro mirror the official `nrepl.core`.

## Notes for jolt

`interrupt` aborts a compute-bound eval at the next safe point, but it can't
preempt one blocked in a foreign call (socket recv, sleep) — that aborts only once
the call returns to Scheme.

The official nREPL implementation can't run unchanged on jolt — its core is tied
to `java.util.concurrent` executors, compiled Java helper classes, a dynamic
classloader, Compiler internals and a JVMTI agent. This library implements the
same wire protocol and behaviours on jolt-native threads.

The cider ops answer from [orchard](https://github.com/clojure-emacs/orchard) and
[compliment](https://github.com/alexander-yakushev/compliment), which run on jolt
as published — the same libraries cider-nrepl uses, so an editor gets the data it
already knows how to read. What is deliberately missing, and why:

* the ops that exist to describe **Java** — `inspect` over Java objects,
  `javadoc`, `xref` (it scans JVM bytecode) — have nothing to describe here;
* `format-code` needs cljfmt; CIDER and Calva both format in the editor by default;
* the `debug` ops instrument code through the JVM compiler's analyzer.

Two things read differently from the JVM:

* **`clojure.core` has no docstrings.** jolt's core functions carry `:ns` and
  `:name` but no `:doc` or `:arglists`, so hover on `map` is thin where hover on
  your own code is complete. `clojuredocs-lookup` fills the gap for core.
* **Go-to-definition covers your code and your dependencies, not the stdlib.**
  jolt bakes `clojure.core` and the stdlib into its binary; those vars report
  their `:resource` (`clojure/string.clj`) and line, but there is no file on disk
  for an editor to open.
* **Exceptions carry no stack of their own.** The frames in
  `analyze-last-stacktrace` come from the backtrace jolt recorded where the
  exception was thrown, which covers the last error in the session.

## Tests

`jolt -M:test` runs the suite (bencode, client, session, completion, lookup,
interrupt, and the cider ops) against an in-process server with the middleware
installed.

The suite probes for the jolt seams named above and skips the tests covering
them when they are absent, the same way the library itself degrades. It says
which tier it ran at on the first line, so a green run doesn't hide what it
skipped.

## Releasing

`CHANGELOG.md` lists changes under `## [Unreleased]` as they merge. To cut a
release:

1. In a PR, move those entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading,
   leave `## [Unreleased]` empty above it, and merge.
2. Tag the merge commit on main and push the tag:
   `git tag -a vX.Y.Z -m vX.Y.Z <sha> && git push origin vX.Y.Z`.

The tag runs `.github/workflows/release.yml`: the checks run against the
tagged commit, the tag is checked to be on main, and a GitHub release is
published with that version's changelog section as its notes. The
[cascade](https://github.com/jolt-lang/ci-builds) also tags this repo when it
moves a jolt-lang pin; a tag with no changelog section gets GitHub's generated
notes instead. A tag that fails makes no release. Fix forward and tag the next
version.
