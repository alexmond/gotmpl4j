# Changelog

All notable changes to gotmpl4j are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to
[Semantic Versioning](https://semver.org/) (numeric `MAJOR.MINOR.PATCH`).

## [Unreleased]

## [1.4.1] - 2026-12-31

### Security
- `gotmpl4j-sprig` now depends on Bouncy Castle (`bcpkix-jdk18on`) 1.87, which fixes the
  advisories open against earlier versions. Users of the sprig crypto functions get it
  transitively.
- Build: Spring Boot parent 4.1.3 (from 4.0.7), which manages httpclient5 5.6.5 and
  httpcore5 5.4.4. The parent is used only for dependency management; the engine has no
  Spring dependency.

### Changed
- Build: Checkstyle 10.12.4 and spring-javaformat 0.0.48, the versions Spring Boot's own build
  uses, with small style fixes for their new rules. No change to the template engine.

## [1.4.0] - 2026-08-22

### Changed
- **The Spring Boot integration moved to its own repository.** `gotmpl4j-spring` and
  `gotmpl4j-spring-boot-starter` are no longer built or released from this repo — they now live
  in [gotmpl4j-spring-boot](https://github.com/alexmond/gotmpl4j-spring-boot), which versions
  each artifact by the Spring Boot line it builds against (`4.1.1.1` for Boot 4.1, `4.0.8.1`
  for Boot 4.0) with one maintained branch per line. The Maven coordinates
  (`org.alexmond:gotmpl4j-spring`, `org.alexmond:gotmpl4j-spring-boot-starter`) are unchanged;
  only the version scheme moved, so those artifacts jump from `1.3.0` to the Boot-tracking
  versions. Module history was preserved in the new repo.

  **Why:** the engine is Spring-free and serves every Boot line from one build, while the
  Spring half must track Boot releases. Splitting lets each half version on its own axis and
  matches the sibling `spring-boot-*` extension libraries.

  **Upgrading:** engine users take `gotmpl4j-core`/`gotmpl4j-sprig` `1.4.0` (no code change —
  the engine is byte-identical to `1.3.0`). Spring Boot users switch the starter's version to
  the one matching their Boot line; no import or property changes.
- This repo's published set is now `gotmpl4j-core` and `gotmpl4j-sprig`. Samples are reduced to
  the two non-Spring examples (`quickstart`, `custom-functions`).

## [1.3.0] - 2026-07-11

### Added
- Shared function registry: `GoTemplateRegistry` + `GoTemplate.builder().registry(...)`. Build
  the `ServiceLoader` result, the template-independent function set (e.g. Sprig's ~260 functions),
  and the reflection caches **once**, then construct lightweight `GoTemplate` instances that reuse
  them while keeping a clean per-instance template namespace and thread isolation. Adds
  `FunctionProvider.isTemplateIndependent()` (default `false`; Sprig overrides to `true`) — an
  additive, non-breaking SPI default. Template-dependent providers (`include`/`tpl`) are re-bound
  per instance, so semantics are unchanged. Cuts per-construction allocation **~69 %**
  (71.7 KB → 22.3 KB/op in `RegistryBenchmark`, `-prof gc`) for callers that build a template per
  operation (e.g. jhelm rendering one chart per call). Thread-safe for concurrent construction and
  execution. ([#119])

### Changed
- `{{ template }}` / `include`: enter a nested template by swapping in fresh, empty scope
  state and restoring the caller's *by reference*, instead of snapshotting and copying the
  whole variable map + scope deque on every call. Removes the per-call O(scope-size) copy that
  Helm-style templates (a `_helpers.tpl` partial invoked from every manifest) pay constantly —
  **−54 % allocation and ~2× throughput** on an include-heavy, deep-scope render
  (`IncludeBenchmark`, 61.5 KB → 28.3 KB/op). Output is byte-identical (conformance green);
  the `Executor` stays thread-confined, so the swap is a per-render field mutation. ([#114])
- Method/field dispatch on data objects is cached: a shared `DispatchCache` indexes a class's
  public methods (grouped by name) and public fields **once per class**, so a method call
  (`{{ .obj.Method x }}`), a no-getter helper method (`{{ .obj.Helper }}`), and a public-field
  read no longer run a fresh `getClass().getMethods()` / `getField()` scan on every access. On a
  POJO/method-dispatch render (`PojoDispatchBenchmark`) this is **−50 % allocation and ~1.2×
  throughput** (2075 → 1713 µs/op, 556 KB → 276 KB/op). The cache is shared like the accessor
  cache (per-instance, or across instances when built from a `GoTemplateRegistry`) so it warms
  once and stays warm — the shape jgomplate namespaces (`{{ strings.ToUpper }}`) hit constantly.
  Resolution semantics are unchanged (getter → Go-style name → field → method; JDK methods still
  skipped) and thread-safe (`ConcurrentHashMap`, deterministic resolution). The pre-1.3
  five-argument `Executor` cache-sharing constructor is retained as a delegating compatibility
  overload, so the added `DispatchCache` constructor parameter is source- and binary-compatible.
  ([#117])
- Function dispatch does a single map lookup on the hot path instead of `containsKey` then `get`
  (the present, non-null case invokes directly; the two error cases keep their distinct messages
  off the hot path). Behaviour and error messages unchanged. Part of [#116]; caching the resolved
  function on the AST node is intentionally deferred — jhelm cross-shares parsed nodes between
  templates with different function maps (`tpl`), so a node-cached function reference is only safe
  once the first-class template-sharing API ([#48]) replaces `getRootNodes()` sharing.
- Scope frames are allocated lazily: every `{{ if }}` / `{{ with }}` / range iteration pushed a
  fresh `ArrayList` undo-journal even when the block declared no variable. It now pushes a shared
  immutable empty frame and promotes it to a real list only on the first `:=` declaration. On a
  declaration-free scope-heavy render (`ScopeFrameBenchmark`) this is **−74 % allocation**
  (6.5 KB → 1.7 KB/op); variable-scoping semantics are unchanged (block-scoped `:=` still unwinds
  on block exit) and the `Executor` stays thread-confined. ([#115])
- Bean property access no longer allocates a method reference per field access:
  `Executor.accessorFor` used `computeIfAbsent(type, this::buildAccessors)`, whose bound
  method reference was allocated on every call — including the steady-state cache hit — and was
  not reliably elided by escape analysis. It now uses get-then-`putIfAbsent`, so the hot hit
  path allocates nothing. **−9 to −12 % allocation** on POJO-field-access renders
  (`TableBenchmark` −10 %, `controlFlow` −12 %, `-prof gc`), confirmed real by a same-JDK
  before/after with zero-delta on no-field-access controls. Output byte-identical; the shared
  `accessorCache` and resolution semantics are unchanged. ([#133])

## [1.2.2] - 2026-07-09

### Added
- Custom action delimiters via `GoTemplate.delims(left, right)` and
  `GoTemplate.builder().delims(left, right)`, mirroring Go's `Template.Delims` (defaults
  `{{` / `}}`; an empty/`null` side resets that side to its default). Comments and trim
  markers apply relative to the configured delimiters. Verified against Go's `TestDelims`
  pairs. ([#120])

## [1.2.1] - 2026-07-09

### Changed
- New (unpublished) **`gotmpl4j-samples`** aggregator with five runnable examples of how to use
  the library: `quickstart` (core API from plain Java), `web-mvc` and `web-flux` (the Spring Boot
  starter's servlet/reactive ViewResolvers), `custom-functions` (the `FunctionProvider`
  extension SPI via ServiceLoader + priority override), and `spring-context` (the gotmpl4j-spring
  `msg`/`env`/security/web functions, rendering a page that changes by role and locale). Not
  deployed to Maven Central.
- `ParseBenchmark` now measures cold parse/compile cost across the same engines as the render
  suite (gotmpl4j, FreeMarker, Mustache, Pebble; Mustache/Pebble forced to re-parse rather than
  hit their template caches). Added a cross-engine *Parse / compile cost* table to the
  Performance page: gotmpl4j parses ~3× faster than FreeMarker and slower than the leaner
  Mustache/Pebble grammars, with parse a one-time cost amortised across renders.
- SonarQube code-smell cleanup and a relaxed test-quality pass (rounding out semver
  false-direction coverage). ([#105], [#106], [#107], [#109])

### Fixed
- Variadic method calls on values now work, matching Go's `text/template`. The executor
  matched methods by exact parameter count and silently resolved a variadic method to nil; it
  now packs the trailing arguments into the varargs array — in both the argument-bearing path
  and the bare `{{ .obj.Variadic }}` (zero-arg) path — while still preferring a fixed-arity
  overload. Method cases sit outside the conformance corpus, so a dedicated parity test guards
  it. ([#111], closes [#110])
- Thread-safe `TemplateCache` cached field; documented the `GoFmt` scratch `ThreadLocal`.
  ([#103])

## [1.2.0] - 2026-06-29

### Added
- New module **`gotmpl4j-spring`** — template functions that read the running Spring
  application ([#90]): `msg` (i18n via `MessageSource`), `env` (Spring `Environment`),
  `bean` (`ApplicationContext` lookup, opt-in via `gotmpl4j.spring.expose-beans`), and Spring
  Security helpers (`hasRole`/`hasAnyRole`/`hasAuthority`/`isAuthenticated`/`username`/
  `principal`) when `spring-security-core` is on the classpath, and servlet request functions
  (`param`/`header`/`cookie`/`session`/`requestUri`/`csrf`) in a web application
  (`spring-web` optional). Auto-configured; ships with the Spring Boot starter.
  ([#91], [#92], [#94]); documented in [#93].

### Changed
- Lexer: replace four `input.indexOf(delim, pos) == pos` "starts-at" checks with `startsWith`,
  removing a per-`{{` scan of the whole remaining template (an O(n²) cost). Parsing a
  Helm-chart-shaped template is **~5× faster** (6.9 ms → 1.3 ms in `ParseBenchmark`), which the
  jhelm chart-render workload pays on every render. Allocation unchanged; parse output identical
  (conformance green). ([#95], [#96])
- Parse allocation: back the `PipeNode`/`ChainNode` lists with `ArrayList` (was `LinkedList`)
  and presize the lexer token list to the template length — −1.5 % parse allocation, structural
  cleanup consistent with #67/#80. ([#97])

## [1.1.5] - 2026-06-29

### Changed
- Parent POM `<description>` aligned with the 1,305-case parity positioning (the published
  Maven Central description now carries the number). ([#76])
- `gotmpl4j-benchmarks` is no longer published to Maven Central — `maven.deploy.skip` is a no-op
  for `central-publishing-maven-plugin`, so the throwaway harness was being bundled on every
  release; fixed with `<skipPublishing>true</skipPublishing>`. ([#82])
- All benchmark numbers refreshed from a high-fidelity 100-iteration run (±1–2 % bands).
  gotmpl4j now out-throughputs native Go+Sprig on **all six** feature workloads — `printf`
  flipped from a ~2× loss to a ~1.2× win after the #83 regex pre-compile. Benchmark methodology
  (always multiple forks + ~100 iterations) documented. ([#89])

### Fixed
- `sprig` `substr`: a negative or out-of-range `end` now slices to the end of the string
  (Masterminds semantics — `substr 1 -1 "pod"` → `"od"`, was `""`); a negative `start` slices
  from the beginning. Indices are clamped defensively. ([#85])

## [1.1.4] - 2026-06-29

### Changed
- `printf`: pre-compile the verb-rewrite regex `Pattern`s to `static final` (they were
  recompiled on every call). −67 % allocation, +57 % throughput. ([#83])

## [1.1.3] - 2026-06-29

### Changed
- Drop the per-function-call argument `subList` wrapper and back `CommandNode` with `ArrayList`
  (was `LinkedList`): −16 % allocation on Sprig-pipeline-heavy templates. ([#80])
- Benchmark the gotmpl4j feature suite against its reference implementation, native Go
  `text/template` + Masterminds/sprig. ([#81])

## [1.1.2] - 2026-06-29

### Changed
- `GoFmt.floatString`: format directly from the `Double.toString` digits with no intermediate
  substrings (−26 % render allocation). ([#77])
- Unsynchronized `StringBuilder` render writer + per-thread float-format scratch reuse
  (−18 % render allocation). ([#78])
- Enriched the cross-engine "stocks" table (conditional + computed ratio) and added the
  gotmpl4j-only feature benchmark suite. ([#79])

## [1.1.1] - 2026-06-28

### Added
- Quantified Go/Sprig conformance at **1,305 cases** and surfaced it in the docs/README; ported
  Go `html/template` `TestTypedContent` (typed safe-content matrix). ([#75])
- Expanded the benchmark to five JVM engines (FreeMarker, Thymeleaf, Mustache, Pebble) + a
  Performance docs page. ([#73])

### Changed
- Back `ListNode` with `ArrayList` and index-iterate the render loops (removes a per-render
  iterator-allocation hot spot). ([#67])
- CI: report tests/coverage + JMH perf to UniTrack; coverage/test badges. ([#70], [#68])

## [1.1.0] - 2026-06-26

### Added
- JMH benchmark module (`gotmpl4j-benchmarks`) + a Go `text/template` reference harness. ([#61])

### Changed
- Cache per-class property accessors, shared across renders (amortise JavaBeans introspection). ([#62])
- Format doubles without `BigDecimal` in the render hot path. ([#63])
- Make `CharUtils.isAnyOf` allocation-free in the lexer hot loop. ([#64])

## [1.0.0] - 2026-06-25

First stable release. The public API is frozen under semantic versioning.

### Added
- The full Go `text/template` engine (lexer → parser → AST → executor) + Go's built-in functions.
- The Sprig function library (`gotmpl4j-sprig`, auto-discovered via `ServiceLoader`).
- Contextual `html/template` auto-escaping (opt-in).
- Spring Boot starter: engine bean, configuration properties, compile cache, MVC/WebFlux
  `ViewResolver`.
- Oracle-based conformance against Go's own `text/template`/`html/template` test tables and
  Sprig's `runt`/`runtv` suites.

## [0.3.2] - 2026-06-24

### Added
- Consolidated pre-1.0 development line (0.1.0 – 0.3.2, 2026-06-23 – 2026-06-24): gotmpl4j
  extracted from [jhelm](https://github.com/alexmond/jhelm) into a standalone project, with the
  engine, Sprig, the Spring Boot starter, the conformance tooling, and Maven Central publishing
  established.
[Unreleased]: https://github.com/alexmond/gotmpl4j/compare/1.4.1...HEAD
[1.4.1]: https://github.com/alexmond/gotmpl4j/compare/1.4.0...1.4.1
[Unreleased]: https://github.com/alexmond/gotmpl4j/compare/1.4.0...HEAD
[1.4.0]: https://github.com/alexmond/gotmpl4j/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/alexmond/gotmpl4j/compare/1.2.2...1.3.0
[1.2.2]: https://github.com/alexmond/gotmpl4j/compare/1.2.1...1.2.2
[1.2.1]: https://github.com/alexmond/gotmpl4j/compare/1.2.0...1.2.1
[1.2.0]: https://github.com/alexmond/gotmpl4j/compare/1.1.5...1.2.0
[1.1.5]: https://github.com/alexmond/gotmpl4j/compare/1.1.4...1.1.5
[1.1.4]: https://github.com/alexmond/gotmpl4j/compare/1.1.3...1.1.4
[1.1.3]: https://github.com/alexmond/gotmpl4j/compare/1.1.2...1.1.3
[1.1.2]: https://github.com/alexmond/gotmpl4j/compare/1.1.1...1.1.2
[1.1.1]: https://github.com/alexmond/gotmpl4j/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/alexmond/gotmpl4j/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/alexmond/gotmpl4j/compare/0.3.2...1.0.0
[0.3.2]: https://github.com/alexmond/gotmpl4j/compare/0.3.1...0.3.2
[#133]: https://github.com/alexmond/gotmpl4j/pull/133
[#120]: https://github.com/alexmond/gotmpl4j/issues/120
[#119]: https://github.com/alexmond/gotmpl4j/issues/119
[#114]: https://github.com/alexmond/gotmpl4j/issues/114
[#117]: https://github.com/alexmond/gotmpl4j/issues/117
[#115]: https://github.com/alexmond/gotmpl4j/issues/115
[#116]: https://github.com/alexmond/gotmpl4j/issues/116
[#48]: https://github.com/alexmond/gotmpl4j/issues/48
[#111]: https://github.com/alexmond/gotmpl4j/pull/111
[#110]: https://github.com/alexmond/gotmpl4j/issues/110
[#109]: https://github.com/alexmond/gotmpl4j/pull/109
[#107]: https://github.com/alexmond/gotmpl4j/pull/107
[#106]: https://github.com/alexmond/gotmpl4j/pull/106
[#105]: https://github.com/alexmond/gotmpl4j/pull/105
[#103]: https://github.com/alexmond/gotmpl4j/pull/103
[#97]: https://github.com/alexmond/gotmpl4j/pull/97
[#96]: https://github.com/alexmond/gotmpl4j/pull/96
[#95]: https://github.com/alexmond/gotmpl4j/issues/95
[#94]: https://github.com/alexmond/gotmpl4j/pull/94
[#93]: https://github.com/alexmond/gotmpl4j/pull/93
[#92]: https://github.com/alexmond/gotmpl4j/pull/92
[#91]: https://github.com/alexmond/gotmpl4j/pull/91
[#90]: https://github.com/alexmond/gotmpl4j/issues/90
[#89]: https://github.com/alexmond/gotmpl4j/pull/89
[#85]: https://github.com/alexmond/gotmpl4j/issues/85
[#83]: https://github.com/alexmond/gotmpl4j/pull/83
[#82]: https://github.com/alexmond/gotmpl4j/issues/82
[#81]: https://github.com/alexmond/gotmpl4j/pull/81
[#80]: https://github.com/alexmond/gotmpl4j/pull/80
[#79]: https://github.com/alexmond/gotmpl4j/pull/79
[#78]: https://github.com/alexmond/gotmpl4j/pull/78
[#77]: https://github.com/alexmond/gotmpl4j/pull/77
[#76]: https://github.com/alexmond/gotmpl4j/issues/76
[#75]: https://github.com/alexmond/gotmpl4j/pull/75
[#73]: https://github.com/alexmond/gotmpl4j/pull/73
[#70]: https://github.com/alexmond/gotmpl4j/pull/70
[#68]: https://github.com/alexmond/gotmpl4j/pull/68
[#67]: https://github.com/alexmond/gotmpl4j/pull/67
[#64]: https://github.com/alexmond/gotmpl4j/pull/64
[#63]: https://github.com/alexmond/gotmpl4j/pull/63
[#62]: https://github.com/alexmond/gotmpl4j/pull/62
[#61]: https://github.com/alexmond/gotmpl4j/pull/61
